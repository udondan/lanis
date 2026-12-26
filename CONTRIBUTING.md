# Contributing

## Setup

With [mise](https://mise.jdx.dev) installed:

```sh
mise install       # Python from .python-version, uv and the linters from mise.toml
mise run setup     # uv sync: .venv with the locked dependencies, including the dev group
```

Without mise, `uv sync` with [uv](https://docs.astral.sh/uv/) does the same.

For the git hooks you also need [qlty](https://docs.qlty.sh/cli/quickstart) and
[jq](https://jqlang.org/download/). Install the hooks once, before your first commit:

```sh
mise run hooks
```

This links every script of `.githooks/` into the hooks directory shared by all worktrees. Run it
again in the main checkout after a hook was added. The
`pre-commit` hook runs the fast checks of CI and aborts the commit if one fails:

- `ruff check src/ tests/` and `tdqs lint` of the MCP tool descriptions (the lint job)
- `qlty check --all`, and a block if the branch adds a code smell compared to `origin/main`
  (the qlty job)
- `actionlint` and `zizmor --offline`, only when the commit changes `.github/` or `mise.toml`
  (the actions job; CI's zizmor also runs its online audits)

It does not run the tests, Docker builds or anything that needs network or secrets. Never skip
the hooks with `--no-verify`.

Dependencies in `pyproject.toml` use exact versions (`==`). After changing them, run `uv lock`
and commit `uv.lock`. CI runs `uv sync --locked`, which fails if the lock file is out of date.

`.python-version` sets the Python version for mise, uv and CI. Keep it in step with the base
image in the `Dockerfile`. The uv version is set in `mise.toml` and, for the image, in the
`Dockerfile`.

| Task                                  | Command                              |
| ------------------------------------- | ------------------------------------ |
| Run the MCP server                    | `mise run server`                    |
| Run the CLI                           | `uv run lanis --help`                |
| Build wheel and sdist                 | `mise run build`                     |
| Lint                                  | `mise run lint`                      |
| Format                                | `mise run format`                    |
| Lint the MCP tool descriptions        | `mise run lint-tools`                |
| Open the MCP inspector                | `mise run inspect`                   |
| Build the Docker image                | `mise run docker-build`              |
| Add the image to a Docker MCP profile | `mise run docker-register [profile]` |
| Both of the above                     | `mise run docker`                    |

The image installs the wheel from `dist/`, so a plain `docker build` needs `uv build` first.
The local `udondan/lanis:latest` then takes the place of the public image in the Docker MCP
Toolkit. `docker pull udondan/lanis` switches back.

## Tests

```sh
mise run test                                   # all tests
mise run test -- tests/test_mcp.py -v           # one file
mise run test -- tests/test_cli.py::TestJson -v # one class or test
```

Without mise: `uv run pytest tests/ -v`.

The offline tests need no account. `tests/test_sdk.py`, `test_parsers.py`, `test_mcp.py` and
`test_cli.py` run against the fakes in `tests/fakes.py`. The tests in `tests/lanisapi/` answer
HTTP requests with `httpx.MockTransport`. The HTML fixtures in `tests/lanisapi/fixtures/` are
synthetic: never add pages recorded from a real account.

`tests/test_live.py` runs against the real portal. It skips unless `LANIS_SCHOOL_ID`,
`LANIS_USERNAME` and `LANIS_PASSWORD` are set. If they are set in your shell, `mise run test`
runs it too.

`tests/data/mcp_golden.json` holds the output of every MCP tool for the fake portal.
`test_mcp.py` compares against it byte for byte, so MCP clients see no change when the code is
refactored. Only update the file when a change to MCP output is intended.

New code needs tests. Codecov fails a pull request if less than 80 % of its changed lines are
covered, or if the coverage of the project drops by more than 1 % against main. Check locally
with:

```sh
uv run pytest tests/ --cov=pylanis --cov-report=term-missing
```

## Linting

Ruff lints and formats the code (`mise run lint`, `mise run format`). There is no type checker.

`mise run lint-tools` runs `tdqs lint`, the deterministic checks of the Tool Definition Quality
Score of Glama, against the MCP server. CI runs it as well, and a warning fails the job.

CI also runs [Qlty](https://docs.qlty.sh/cli/quickstart) with the configuration in
`.qlty/qlty.toml`. `qlty check --all` runs security and Docker linters (bandit,
radarlint-python, hadolint, trivy and secret scanners) and must report no issues. A pull request
fails if it adds a code smell (complexity, duplication, too many parameters) compared to main.
Check both before pushing:

```sh
qlty check --all
qlty smells --upstream origin/main
```

Changes to `.github/` are checked with `actionlint` and `zizmor .`, in the versions of
`mise.toml`.

## The real portal

Schulportal Hessen is the school portal of the state of Hesse, not a test service. Check a change
by hand with your own account and only as much as you need: the CLI (`uv run lanis ...`), the MCP
inspector (`mise run inspect`) or `mise run test -- tests/test_live.py -v`. Never run it in
loops or scripts that run unattended. `conversations --number -1` loads all messages and puts a
heavy load on the server.

CI runs the live tests on every run with one shared account. Many logins at once look
suspicious, so `udondan/boarding-gate` lets only one run at a time take its turn, and every job
of `test.yml` waits for it. Pull requests from forks get no secrets: they skip the wait and the
live tests.

The Vertretungsplan and Nachrichten apps are tested only offline, because the test school does
not use them. `test_substitution_plan` skips on weekends.

## Code rules

- All functions have full type annotations. Use `Optional[X]` rather than `X | None`, like the
  existing code.
- Fetching data and turning lanisapi objects into models belongs in `Lanis` (`client.py`).
  Parsing scraped HTML belongs in `parsers.py` (pure functions, no HTTP). Markdown and JSON
  output belongs in `formatting.py`, one `<thing>_view()` per data type.
- The MCP server and the CLI only call `Lanis` and render views. They hold no parsing or
  formatting logic.
- A new data type usually needs a model, a `Lanis` method, a view, an MCP tool and a CLI
  subcommand, plus tests for each.
- Every MCP response goes through `truncate()` (`CHARACTER_LIMIT = 25_000`). Never bypass it.
- MCP tools only read. Their parameters are top-level arguments, each with a
  `Field(description=...)`. The docstring says when to use the tool rather than a sibling, names
  the fields of the result and quotes the exact empty and error messages.
- Error strings start with `Error:` and a space. The CLI prints them to stderr and
  exits with code 1.
- The library never writes to the working directory and never prints: stdout belongs to the
  stdio MCP transport. Log with `logging.getLogger(__name__)`.
- `src/pylanis/lanisapi/` is based on LanisAPI 0.4.1 (MIT, Dacjan Gapinski). Keep
  `src/pylanis/lanisapi/LICENSE` and its entry in `license-files` in `pyproject.toml`.
- On pull requests, the `changes` job of `test.yml` (`dorny/paths-filter`) decides whether lint,
  the tests and the Docker job run. When the code, the tests or the image start to depend on
  another file, add it to that filter, or the tests silently skip.
- CodeQL (`.github/workflows/codeql.yml`) runs from `test.yml`, one analysis per language, each
  only when its `codeql-<language>` filter matches. The `required` job covers it: a skipped
  analysis passes, and an analysis fails on an open alert of severity `error` or of security
  severity high or above. Fix such an alert, or dismiss a false positive on GitHub with its
  reason (for example "used in tests"): a dismissed alert no longer blocks.

## Documentation

The README is in German. Keep it in step with the code: the table of available data (SDK
methods, CLI commands and MCP tools), the environment variables, the tool count of the Docker
MCP Toolkit check and the error messages. `docker-mcp.yml` lists the secrets of the Docker MCP
Toolkit.

When a change touches what the docs describe, update every document that describes it in the
same change: [README.md](README.md), [SECURITY.md](SECURITY.md), [DOCKERHUB.md](DOCKERHUB.md)
and `docker-mcp.yml`. DOCKERHUB.md is the page of the image on Docker Hub (quick start,
environment variables, commands and MCP tools, tags, signature), also in German. The publish
workflow sets it on every release. Docker Hub takes at most 25,000 bytes, and every link must be
an absolute URL.

## Commits

Commit messages and pull request titles follow
[Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` and `fix:` only for changes to the shipped package or image. They start a release.
- `build(deps):` for updates of runtime dependencies, including `uv.lock` and the final base
  image of the `Dockerfile`, as these ship to users.
- `chore:` for tooling, CI, configuration and dev dependencies (`chore(deps):`).
- `docs:`, `test:`, `refactor:`, `ci:` and the other types for everything else. They do not
  start a release.

Pull requests are squash merged with their title as the commit message, so the title must be a
conventional commit too. `.github/workflows/pr-conventional-title.yml` checks it.

## Releases

release-please keeps a release pull request (`chore: release x.y.z`) open that bumps the version
in `pyproject.toml`, `uv.lock` and `server.json` and updates `CHANGELOG.md`. Do not change these
versions by hand. Every Monday the release pull request is set to auto-merge. Merging it creates
the GitHub release, which starts `publish.yml`: it uploads the package to PyPI as `pylanis`,
pushes and signs the Docker image `udondan/lanis`, sets its Docker Hub description from
`DOCKERHUB.md` and lists the release in the MCP Registry.

If a run fails, start `publish.yml` by hand on `main` with the tag of the release
(`gh workflow run publish.yml --ref main -f tag=v1.2.3`): a re-run of the failed run uses the
workflow of the tag and would repeat a fixed mistake. Every job skips what is published already,
so a run for a complete release only sets the Docker Hub description again.

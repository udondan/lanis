# AGENTS.md

Instructions for coding agents. `CLAUDE.md` is a symlink to this file.

Read [CONTRIBUTING.md](CONTRIBUTING.md) before you change anything: its rules for
setup, tests and commits apply to agents too. Run `mise run hooks` before the first commit, and
never bypass the git hooks with `--no-verify`.

This package gives access to the German school portal "Schulportal Hessen (Lanis)" in three ways:
a Python SDK (`from pylanis import Lanis`), a command line tool (`lanis`) and an MCP
(Model Context Protocol) server (`lanis mcp`, built on the MCP Python SDK's MCPServer).
It is published on PyPI as `pylanis` (repo `udondan/lanis`).

## Project Layout

```text
src/pylanis/
  __init__.py      # public API: Lanis, models, errors, __version__
  errors.py        # LanisError, ConfigurationError, SessionExpiredError
  models.py        # dataclasses returned by the SDK
  parsers.py       # pure HTML -> model functions for scraped pages (no HTTP)
  client.py        # the Lanis class: credentials, session, one method per data type
  formatting.py    # View objects: JSON data + markdown renderer, shared by CLI and MCP
  mcp.py           # MCPServer with all @mcp.tool definitions, create_server()/run_server()
  cli.py           # argparse CLI: main() for `lanis`
  lanisapi/        # Lanis library, based on LanisAPI 0.4.1 (MIT), keep its LICENSE
    client.py      #   LanisClient facade: caches, re-login when the session ends
    session.py     #   LanisSession: one httpx.Client, login page detection
    auth.py        #   login flow
    cryption.py    #   AES/RSA handshake for the Nachrichten app
    store.py       #   MemorySessionStore, FileSessionStore
    models.py      #   dataclasses
    apps.py, calendar.py, conversations.py, schools.py, substitution.py, tasks.py
                   #   one module per Lanis app: fetch_*(session, ...) and pure parse_*(raw)
tests/
  conftest.py      # make_lanis() and the `portal` fixture
  fakes.py         # fake LanisClient and fake portal pages
  data/mcp_golden.json  # recorded MCP tool output that must not change
  lanisapi/        # offline tests of the library (httpx.MockTransport, no account needed)
  test_sdk.py, test_parsers.py, test_mcp.py, test_cli.py
  test_live.py     # live tests (require credentials, skip without them)
pyproject.toml     # build, dependencies and tool config (ruff, pytest)
uv.lock            # locked versions with hashes, used by dev, CI and the Docker image
.python-version    # Python version for mise, uv and CI
```

Data flow: CLI / MCP -> `Lanis` (client.py) -> lanisapi + `parsers.py` -> models ->
`formatting.py` views -> JSON or markdown.

## Code Patterns

### Type Annotations

- Python 3.11 or newer
- Use `Any` from `typing` when the type is truly dynamic
- Use `tuple[...]` (lowercase) for return tuples, not `Tuple`

### Imports

Order imports in three groups separated by blank lines:

1. Standard library (`os`, `json`, `datetime`, `enum`, `typing`)
2. Third-party (`mcp`, `pydantic`, `httpx`)
3. Local (`from pylanis.client import ...`, `from pylanis.lanisapi import ...`)

Use `import X as _X` for internal/private imports that should not
be part of the public namespace (e.g., `from pylanis.lanisapi import School as _LanisSchool`).

### Naming Conventions

- `snake_case` for all functions, variables, and module names
- `PascalCase` for Pydantic models, Enum classes and annotated parameter types
  (e.g., `ResponseFormat`, `Format`)
- Private helpers and module-level state: prefix with `_` (e.g., `_active`,
  `_handle_error`, `_to_str`)
- MCP tool functions: `lanis_<action>` (e.g., `lanis_get_tasks`, `lanis_get_calendar`) —
  this is the **Python function name**; the MCP `name=` string omits the `lanis_`
  prefix (see below)
- Constants: `UPPER_SNAKE_CASE` (e.g., `CHARACTER_LIMIT = 25_000`)

### MCP Tool Pattern

Every tool follows this structure:

```python
@_read_only_tool("<action>", "Human-Readable Title")
async def lanis_<action>(
    folder_id: Annotated[Optional[str], Field(description="...")] = None,
    response_format: Format = ResponseFormat.MARKDOWN,
) -> str:
    """What the tool returns, in one line.

    When to use it, and which sibling tool to use instead for neighbouring
    questions. The fields of the result in one or two sentences.

    Returns "No ... found." if empty, "Error: ..." on failure.
    """
    return _respond(
        lambda: formatting.<thing>_view(_lanis().get_<thing>(folder_id)),
        response_format,
    )
```

The docstring and the `Field` descriptions are what MCP clients see, and
Glama scores them (Tool Definition Quality Score):

- Never wrap the parameters in one model: the extra nesting makes the tool look
  more expensive to call than its siblings. `Format` is the shared
  `response_format` parameter.
- Name the result's fields in prose instead of repeating a JSON schema.
- The test `test_every_parameter_has_a_description` checks that every
  parameter has a description.

### Error Handling

- The SDK raises exceptions: `ConfigurationError` for incomplete credentials,
  `SessionExpiredError` after resetting an expired session
- MCP tools return `_respond(...)`, which catches every exception and turns it into a
  message with `_handle_error(e)`; that resets the client on an expired session. Only
  input checks before it (like the dates of `get_calendar`) return their own `Error: ...`
- Empty-result messages use plain English: `"No tasks found."`, `"No events this month."`
- Swallow exceptions silently only in cleanup paths (e.g., `Lanis.reset()` -> `close()`)

### Output Formatting

- A `View` holds the JSON data, a markdown renderer and an optional empty-result message
- MCP output goes through `truncate(view.render(fmt))`; CLI JSON prints `view.data` in full
- Use `_to_str(value)` whenever accessing fields from lanisapi objects; never assume non-None
- Markdown output uses `#`/`##`/`###` headings, `**Bold:**` labels, and list items
  that start with a dash and a space
- JSON output uses `to_json()` (`indent=2, ensure_ascii=False`)
- Dates formatted as `YYYY-MM-DD`, datetimes as `YYYY-MM-DD HH:MM`

### Section Dividers

Separate logical sections in `mcp.py` and `formatting.py` (one per tool or data
type) with a divider comment:

```python
# ---------------------------------------------------------------------------
# Tool: lanis_get_<name>
# ---------------------------------------------------------------------------
```

### Docstrings

- Module-level: describe purpose and required environment variables
- Function-level: one-line summary, then full description, then Args/Returns/Error Handling;
  MCP tools follow the MCP Tool Pattern above instead
- Short private helpers: single-line docstring is sufficient

## Key Architectural Notes

- `Lanis` logs in lazily on the first call that needs it; `reset()` drops the session
- Each `Lanis` has its own `LanisClient` and HTTP session, so several accounts can be used in
  one process
- The MCP server holds one `Lanis` in `_active`; `_lanis()` falls back to `Lanis.from_env()`
- `data_dir` (`LANIS_DATA_DIR`) keeps the session in `session.json` (`FileSessionStore`);
  without it the session lives in memory only
- `src/pylanis/lanisapi/` is based on the archived LanisAPI 0.4.1 (upstream tag `v0.4.1`,
  commit `a83151e`) and maintained here
- A response that shows the Lanis login page raises `LoginPageRedirectError`.
  `LanisClient` then logs in again once (account auth only); the scraped pages in
  `client.py` go through `LanisClient.get_page()` to get the same behavior. When it still
  reaches `Lanis`, it becomes `SessionExpiredError`

## Documentation

- When a change touches what the docs describe, update every document that describes it in
  the same change: README.md (in German), SECURITY.md, DOCKERHUB.md and `docker-mcp.yml` (see
  CONTRIBUTING.md).
- DOCKERHUB.md is the page on Docker Hub, set by the publish workflow on every release. Keep
  its quick start, environment variables, commands, MCP tools and tags in step with the
  README. Docker Hub takes at most 25,000 bytes, and every link must be an absolute URL.

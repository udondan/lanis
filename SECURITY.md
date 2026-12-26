# Security

## Reporting a vulnerability

Please report vulnerabilities privately through
[GitHub security advisories](https://github.com/udondan/lanis/security/advisories/new),
not in a public issue.

## Scope

lanis reads personal school data of one account from Schulportal Hessen (Lanis): timetable,
substitution plan, calendar, tasks, messages, files and votes. It only reads and changes nothing
in the portal. All MCP tools are marked read-only.

Credentials come from the caller: SDK parameters, or the environment variables `LANIS_SCHOOL_ID`,
`LANIS_SCHOOL_NAME`, `LANIS_SCHOOL_CITY`, `LANIS_USERNAME`, `LANIS_PASSWORD` and
`LANIS_SESSION_ID` for the CLI and the MCP server. lanis does not store the password. With
`LANIS_DATA_DIR` set, it writes the session id and the school id to `session.json` in that
directory, created with mode 0600. The file names the account only by a SHA-256 hash of school
and username. Without `LANIS_DATA_DIR` the session stays in memory.

lanis talks only to hosts under `schulportal.hessen.de` over HTTPS. The data it reads goes to
the caller: the SDK, the CLI's output, or, through the MCP server, to the AI assistant and its
model provider. lanis itself sends it nowhere else.

Text from the portal, like messages, task descriptions and file names, is untrusted. The MCP
server returns it as tool output without marking it, so clients must treat it as data, never as
instructions.

The MCP server only runs over stdio and opens no network port. The Docker image runs as the
unprivileged user with uid 10001. lanis needs no elevated rights.

## Verifying releases

The Docker images `udondan/lanis` are signed with [cosign](https://github.com/sigstore/cosign)
by the release workflow, keyless through GitHub OIDC:

```sh
cosign verify udondan/lanis:latest \
  --certificate-identity-regexp '^https://github\.com/udondan/(py)?lanis/\.github/workflows/publish\.yml@refs/(tags/v[0-9]+\.[0-9]+\.[0-9]+|heads/main)$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

A release is signed from its tag (`refs/tags/v…`). When a failed release is finished by a run
started by hand on `main`, its signature names `refs/heads/main`.

The PyPI package `pylanis` is uploaded with Trusted Publishing from the same workflow.

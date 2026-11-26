# Versioning

LitGraph follows [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html): `MAJOR.MINOR.PATCH`.

## Source of truth

The root `VERSION` file holds the current version as a single line, without a `v` prefix. The whole monorepo (backend, MCP servers, frontend) shares this one version and is released together.

When the build files are added, they must take their version from `VERSION` rather than repeat it:

- `pyproject.toml`: declare `dynamic = ["version"]` and read the file through the build backend.
- `frontend/package.json`: keep the `version` field equal to `VERSION`; the release step below updates both.
- The API should report the same value in its OpenAPI metadata and health endpoint.

Git tags are the version with a `v` prefix, for example `v0.2.0`.

The technical design document has its own document version in its header (`TDD-LITGRAPH-001`). That number tracks revisions of the design text and is independent of the project version.

## What counts as the public interface

A change is breaking if it requires a client, an operator, or stored data to change. For LitGraph that means:

- the REST and WebSocket API under `/api/v1` and `/ws`;
- MCP tool names, arguments, results, and resource URIs;
- the constrained-output schemas (`PaperMatrixRow`, `PaperRelationEdge`, and the other agent output models);
- the RabbitMQ message envelopes, exchanges, queues, and routing keys;
- the PostgreSQL and Neo4j schemas, when a change cannot be applied by an automatic forward migration;
- environment variables and Docker Compose service names that a deployment depends on.

## When to bump

| Bump | When |
| :--- | :--- |
| `MAJOR` | A breaking change to any interface above. |
| `MINOR` | New backward-compatible functionality: a new endpoint, tool, optional field, agent capability, or UI view. Database changes that ship with a forward migration. |
| `PATCH` | Backward-compatible bug fixes, performance work, and documentation. |

While the version is `0.y.z` the interface is not yet stable: breaking changes bump `MINOR`, and everything else bumps `PATCH`. Version `1.0.0` marks the first release whose interfaces are considered stable.

Pre-releases use a suffix such as `0.3.0-rc.1`.

## Changelog

`CHANGELOG.md` follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

- Every change that a user, operator, or integrator would notice adds a line under `## [Unreleased]` in the same pull request.
- Use the standard groups: `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`.
- Mark breaking changes with a leading `**Breaking:**`.
- Write entries for the reader of the release, not as a commit log. Internal refactors with no visible effect do not need an entry.

## Releasing

1. Decide the new version from the entries under `[Unreleased]`.
2. Write the version to `VERSION` (and to `frontend/package.json` once it exists).
3. In `CHANGELOG.md`, rename `[Unreleased]` to `[X.Y.Z] - YYYY-MM-DD`, add a new empty `[Unreleased]` section above it, and update the comparison links at the bottom of the file.
4. Commit as `Release vX.Y.Z`.
5. Tag and push:

   ```bash
   git tag -a vX.Y.Z -m "Release vX.Y.Z"
   git push origin main --follow-tags
   ```

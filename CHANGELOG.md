# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html). The versioning policy and release steps are in [docs/VERSIONING.md](docs/VERSIONING.md).

## [Unreleased]

### Added

- `docs/DECISIONS.md`, recording five design decisions (D-001 to D-005) with their reasoning.
- `docs/IMPLEMENTATION_PLAN.md`, with nine milestones, their tasks, dependencies, and exit checks.

### Changed

- Technical design document revised to version 1.1.0:
  - `task_category` is defined per topic instead of being a fixed enum.
  - `litgraph-kg-mcp` writes the `:MENTIONS_ENTITY` bridge between the two graph layers.
  - Rejecting a paper now also purges it from LightRAG, through a new `paper.purge` queue and `delete_paper_from_lightrag` tool; `papers` gains `rejected_at`.
  - Long-running jobs get explicit delivery semantics: one-hour consumer timeout, delivery limit of 3, a claim step, and a 45-minute sprint limit.
  - Synthesis export is a synchronous endpoint; the unused `synthesis.export` routing key is removed.

## [0.1.0] - 2026-11-26

Design baseline. No implementation yet.

### Added

- Technical design document `docs/TDD.md` (`TDD-LITGRAPH-001`, document version 1.0.1).
- `README.md` describing the planned system.
- `CLAUDE.md` with guidance for AI coding assistants.
- Semantic versioning policy (`docs/VERSIONING.md`), `VERSION` file, and this changelog.

[Unreleased]: https://github.com/cahya-wirawan/LitGraph/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/cahya-wirawan/LitGraph/releases/tag/v0.1.0

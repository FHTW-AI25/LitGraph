# Implementation Plan

This plan turns the technical design ([TDD.md](TDD.md), version 1.1.0) and the accepted decisions ([DECISIONS.md](DECISIONS.md)) into an ordered set of milestones. It refines the four-week split in TDD §12.2: the same four workstreams and the same calendar, broken into tasks with dependencies and a check that proves each milestone is done.

## How to use this plan

- Each numbered task is sized to become one GitHub issue. Use the task ID (for example `M2.4`) in the issue title, and group issues under a GitHub milestone per plan milestone.
- A milestone is finished only when every item in its **Exit check** has been demonstrated, not when its tasks are merged.
- Workstream tags follow TDD §12.2: **[Infra]** backend and infrastructure, **[Agents]** ADK and MCP, **[KG]** knowledge graph and evaluation, **[FE]** frontend studio.
- If implementation shows the design is wrong, change the TDD (and add a decision entry if it is a real choice) in the same pull request. Do not let the code and the TDD drift apart.

## Guiding rules

1. **Walking skeleton first.** By the end of week 2 a sprint must travel the whole path (browser, API, queue, worker, WebSocket, browser) with a stub workflow, before any agent is clever. Integration problems are the main schedule risk, so they are found first.
2. **Contracts before implementations.** The shared Pydantic schemas, MCP tool signatures, message envelopes, and OpenAPI types are written and frozen early, so the four workstreams can build against them in parallel.
3. **No LLM in CI.** Automated tests use a fake model and recorded tool responses. Runs against real models are manual, because they cost money and are not deterministic.
4. **Real stores in integration tests.** PostgreSQL, Neo4j, and RabbitMQ run as containers in tests. The design depends on their specific behaviour (`uuidv7()`, `search_path`, quorum queues), which mocks would hide.

## Proposed tooling

The TDD does not fix test and lint tools. This plan proposes the following; confirm or change them in M0, then record the real commands in `CLAUDE.md` and `CONTRIBUTING.md`.

| Area | Tool |
| :--- | :--- |
| Python tests | `pytest`, `pytest-asyncio`, `testcontainers` |
| Python lint and format | `ruff` |
| Python types | `pyright` |
| Frontend tests | `vitest`, React Testing Library |
| Frontend lint | `eslint`, `tsc --noEmit` |
| End-to-end | Playwright against the Compose stack |
| CI | GitHub Actions: lint, type check, unit and integration tests on every pull request |

## Milestone overview

| Milestone | Week | Outcome |
| :--- | :--- | :--- |
| M0 Foundations | 1 | Repository builds, data services start, risky assumptions tested |
| M1 Data layer and auth | 1 | Schema migrated, a user can log in and create a topic |
| M2 MCP servers | 1 to 2 | Three tool servers pass contract tests |
| M3 Walking skeleton | 2 | A stub sprint runs end to end with live events and one trace |
| M4 Agent workflow | 2 to 3 | A real sprint produces a matrix, a graph, and grounded LaTeX |
| M5 APIs and studio views | 2 to 3 | The studio shows and manipulates sprint results |
| M6 Hardening | 3 | Security controls and failure handling are tested |
| M7 Evaluation | 3 to 4 | Four ablation modes run over the gold dataset |
| M8 Production readiness | 4 | Production auth validated, documentation complete, `1.0.0` released |

```mermaid
flowchart LR
    M0 --> M1 --> M3
    M0 --> M2 --> M4
    M3 --> M4 --> M5
    M1 --> M5
    M4 --> M6
    M4 --> M7
    M5 --> M7
    M6 --> M8
    M7 --> M8
```

M2 and M3 run in parallel. The frontend tasks in M1 and M5 can start against the OpenAPI contract and mocked responses before the backend behind them is complete.

## M0 Foundations (week 1, first two days)

**Depends on:** nothing.

1. `M0.1` [Infra] Create `pyproject.toml` and `uv.lock` for one project covering `backend/` and `mcp_servers/`; read the version from `VERSION`.
2. `M0.2` [Infra] Add `docker/` (`Dockerfile.backend`, `Dockerfile.frontend`, `nginx.conf`, `init-pg.sql`) and `docker-compose.yml` from TDD §11.
3. `M0.3` [Infra] Add `.env.example` covering every variable the Compose file and services read, and a configuration reference table in the README.
4. `M0.4` [Infra] Set up `ruff`, `pyright`, `pytest`, and the GitHub Actions workflow.
5. `M0.5` [FE] Scaffold `frontend/` with Vite, React, TypeScript, Tailwind CSS v4, and shadcn/ui; add `eslint` and `vitest`.
6. `M0.6` [Infra] Fix `.gitignore`: the stock Python rules ignore `lib/`, `build/`, and `dist/` everywhere, which would hide `frontend/src/lib/`.
7. `M0.7` [Infra] Add `CONTRIBUTING.md` (branching, commits, changelog rule, how to run checks) and choose a `LICENSE`.
8. `M0.8` [Agents] Decide where the shared schemas live so that both `backend/` and `mcp_servers/` import one definition. Proposal: `backend/schemas/`; add it to the layout in TDD §12.1.
9. `M0.9` [All] Run the verification spikes listed under [Assumptions to verify first](#assumptions-to-verify-first), half a day each at most, and record the results in `DECISIONS.md` where they change the design.

**Exit check**

- `docker compose up postgres neo4j rabbitmq` reaches healthy, and the Neo4j Browser opens on `127.0.0.1:7474`.
- CI is green on an empty test suite for both Python and frontend.
- `git status` shows a new file under `frontend/src/lib/` as untracked rather than ignored.
- Every spike has a written result.

## M1 Data layer and authentication (week 1)

**Depends on:** M0.

1. `M1.1` [Infra] Implement the SQLAlchemy models for every table in TDD §5.2, including `refresh_tokens` and `papers.rejected_at`, on the `UUIDv7TimestampMixin`.
2. `M1.2` [Infra] Configure `alembic/env.py` (`include_schemas`, `version_table_schema`, `include_object` filter) and create the first migration.
3. `M1.3` [Infra] Configure the ADK session store and LightRAG connections with explicit `search_path` values, and add a test that fails if either library creates a table in the `litgraph` schema.
4. `M1.4` [KG] Apply the Neo4j constraints and indexes from TDD §4.3 on service startup, idempotently.
5. `M1.5` [Infra] Implement settings, the dev-mode auth strategy, JWT cookies, refresh-token rotation with reuse detection, CSRF checks, and the startup guard for `APP_ENV=production` with `AUTH_MODE=dev`.
6. `M1.6` [Infra] Implement the Google OAuth strategy behind the same interface. Full validation happens in M8.
7. `M1.7` [Infra] Implement the topics endpoints, including the add-only rule for a topic's `task_category` list.
8. `M1.8` [FE] Build the application shell, the editorial theme from TDD §9.1, the login flow, and topic create/list/edit.
9. `M1.9` [FE] Generate TypeScript types from the OpenAPI schema and wire the generation into the build.

**Exit check**

- `alembic upgrade head` succeeds on an empty database, and a following autogenerate produces an empty migration that mentions no ADK or LightRAG table.
- In the browser, the seeded demo user can log in, create a topic, reload the page, and still be logged in after the access token has expired.
- The API refuses to start with `APP_ENV=production` and `AUTH_MODE=dev`, and `/api/v1/auth/dev/login` returns 404 when `AUTH_MODE=prod`.

## M2 MCP servers (weeks 1 to 2)

**Depends on:** M0. Runs in parallel with M1 and M3.

1. `M2.1` [Agents] Implement the shared schemas: `PaperMatrixRow`, `PaperRelationEdge`, `paper_matrix_row_for`, `SearchPlan`, `GapAnalysisReport`, `LaTeXSynthesisBundle`, and the message envelopes.
2. `M2.2` [Agents] Implement the common server base: bearer-token validation, role derived from the token, rejection of mutating tools for a read-only token, and tracing.
3. `M2.3` [Agents] `academic-search-mcp`: `search_openalex`, `search_arxiv`, `snowball_citations`.
4. `M2.4` [Agents] `academic-search-mcp`: `download_open_pdf` with the host allowlist, post-DNS private-address check, redirect re-validation, content-type check, and size cap.
5. `M2.5` [KG] `corpus-rag-mcp`: LightRAG configured with the PostgreSQL and Neo4j storages and per-topic workspaces.
6. `M2.6` [KG] `corpus-rag-mcp`: `ingest_pdf_to_lightrag` (PyMuPDF4LLM, section extraction, deterministic document ID), `query_lightrag`, the `paper://` resources, and `delete_paper_from_lightrag`.
7. `M2.7` [Agents] `litgraph-kg-mcp`: `get_corpus_blocklist`, `upsert_paper_matrix` (with per-topic category validation), `upsert_paper_edge`, `get_verified_papers_for_topic`, `export_bibtex`.
8. `M2.8` [KG] `litgraph-kg-mcp`: `query_coverage_matrix`, `find_contradictions`, and the `:MENTIONS_ENTITY` bridge written inside `upsert_paper_matrix`.

**Exit check**

- Every tool has a contract test that calls it over Streamable HTTP against real PostgreSQL and Neo4j containers.
- A read-only token receives `403` on every mutating tool.
- `download_open_pdf` rejects a host outside the allowlist, a hostname that resolves to a private address, an allowlisted URL that redirects to a private address, a non-PDF response, and a file over 25 MB.
- Ingesting a sample PDF and then querying its topic returns content from it; querying a different topic does not.
- Calling `upsert_paper_matrix` twice with the same row leaves one PostgreSQL row and one `:Paper` node.

## M3 Walking skeleton (week 2)

**Depends on:** M1.

1. `M3.1` [Infra] Declare the RabbitMQ topology from TDD §6.1 with the queue arguments from §6.3, idempotently at startup.
2. `M3.2` [Infra] Implement `POST /api/v1/topics/{topic_id}/sprints` (creates the sprint row, publishes the envelope, returns `202`) and `GET /api/v1/sprints/{sprint_id}`.
3. `M3.3` [Agents] Implement the sprint consumer with the claim step, acknowledgement at a final state, the wall-clock limit, and a stub workflow that emits a fixed sequence of events without calling a model.
4. `M3.4` [Infra] Implement the event relay: worker publishes to `litgraph.events`, the API consumes and forwards to `WS /ws/sprints/{sprint_id}`, and events are persisted to `sprint_events`.
5. `M3.5` [Infra] Set up OpenTelemetry in the API, worker, and MCP servers, with `traceparent` carried through RabbitMQ and export to Langfuse.
6. `M3.6` [FE] Build the "New Research Sprint" dialog, the `useSprintWebSocket` hook, and the live sprint rail.

**Exit check**

- Starting a sprint in the browser shows the stub events arriving live, and the sprint row moves from `queued` to `running` to `completed`.
- Killing the worker in the middle of a job causes the job to be redelivered and completed by another worker; a redelivery of a completed sprint is dropped.
- Langfuse shows one trace containing the HTTP request, the queue hop, and the worker spans.

## M4 Agent workflow (weeks 2 to 3)

**Depends on:** M2 and M3.

1. `M4.1` [Agents] Build the ADK workflow graph from TDD §3.1 with the stub replaced node by node.
2. `M4.2` [Agents] Implement `search_strategist` with its tool scope, the three-call search limit, and blocklist filtering.
3. `M4.3` [Agents] Implement `CandidateGate`: download each candidate, insert the `papers` row, fan out only the successes.
4. `M4.4` [Agents] Implement the `paper_extractor` fan-out and join, using the per-topic row model as `output_schema`.
5. `M4.5` [Agents] Implement the `after_tool_callback` that sanitises retrieved text and wraps it in `<untrusted_paper_excerpt>`.
6. `M4.6` [KG] Implement `gap_taxonomy_analyst` over the coverage and contradiction tools.
7. `M4.7` [Agents] Implement `synthesis_reviewer` and the deterministic `GroundingRouter` with its three-retry limit.
8. `M4.8` [Agents] Implement `PGVectorMemoryService`, the sliding-window compaction callback, and the commit-memory step.
9. `M4.9` [Agents] Emit progress events from workflow callbacks in the shape the frontend already consumes from M3.

**Exit check**

- A real sprint on a small topic (five papers or fewer) finishes with matrix rows in PostgreSQL, a canonical graph in Neo4j, and a synthesis artifact whose grounding audit reports every citation verified.
- `GroundingRouter` unit tests cover: all keys valid (finalize), one invented key (revise), and three failed revisions (sprint fails rather than looping).
- A fixture PDF containing an instruction such as "ignore previous instructions" does not change the extractor's output structure or cause an unexpected tool call.
- A second sprint on the same topic does not re-ingest papers from the first.

## M5 APIs and studio views (weeks 2 to 3)

**Depends on:** M1 for the frontend shell, M4 for real data. Frontend work can start against mocked responses.

1. `M5.1` [Infra] Papers endpoints: paginated list with the UUID v7 cursor, and upload (writes to the artifact volume, publishes `paper.ingest`).
2. `M5.2` [Infra] Implement the ingest consumer for `q.lightrag.ingest` and `q.lightrag.purge`.
3. `M5.3` [Infra] Reject endpoint with both stages from decision D-003.
4. `M5.4` [KG] Graph endpoint (canonical layer with the optional LightRAG overlay) and gaps endpoint.
5. `M5.5` [Infra] Synthesis endpoints: latest artifact and the synchronous zip export.
6. `M5.6` [FE] Knowledge graph canvas, layer toggle, and the provenance drawer with the reject action.
7. `M5.7` [FE] Paper matrix table and gap heatmap.
8. `M5.8` [FE] LaTeX synthesis studio with clickable citations, preview, and export.

**Exit check**

- In the browser, a running sprint adds nodes to the graph and rows to the matrix without a reload.
- Rejecting a paper removes it from the matrix and graph immediately; after the purge job completes, `query_lightrag` no longer returns its content, and a new sprint does not select it again.
- The exported zip contains `related_work.tex`, `comparison_table.tex`, and `references.bib`, and every `\cite` key in the `.tex` files exists in the `.bib` file.
- An uploaded PDF appears in the topic's papers and becomes retrievable.

## M6 Hardening (week 3)

**Depends on:** M4.

1. `M6.1` [Infra] Add the custom trace attributes from TDD §10.1 and build the Langfuse dashboard.
2. `M6.2` [Infra] Verify dead-letter handling: a job that crashes its worker three times lands in `q.deadletter` and its sprint is marked `failed`.
3. `M6.3` [Agents] Verify the least-privilege matrix from TDD §3.2: each agent can call only the tools listed for it.
4. `M6.4` [Infra] Test that no endpoint or tool accepts raw Cypher or SQL, and review every query for parameter binding.
5. `M6.5` [Infra] Test the Compose network segmentation: the data stores are unreachable from the frontend container.
6. `M6.6` [Agents] Tune latency and token use, and handle schema-validation failures from the model without failing the whole sprint.

**Exit check**

- Each control in TDD §8.2 has an automated test that fails when the control is removed.
- A sprint that exceeds the wall-clock limit ends as `failed` with an error event visible in the studio.
- A paper whose extraction fails validation is skipped and reported; the rest of the sprint completes.

## M7 Evaluation (weeks 3 to 4)

**Depends on:** M4 and M5.

1. `M7.1` [KG] Write `eval/README.md`: the gold dataset format and exact definitions of each metric (citation grounding rate, schema pass rate, duplicate suppression, contradiction recall, token cost, latency percentiles).
2. `M7.2` [KG] Build the 30-paper gold dataset with expected matrix rows, relations, and known contradictions.
3. `M7.3` [Agents] Implement the three ablation configurations (`single_agent`, `unconstrained_json`, `no_ltm_no_lightrag`) as variants of the workflow builder, selected by `ablation_mode`.
4. `M7.4` [KG] Implement `eval/run_benchmarks.py` and the Langfuse metric exporter.
5. `M7.5` [FE] Build the benchmark and ablation panel.

**Exit check**

- One command runs all four modes over the gold dataset and writes a comparison table.
- Running the same mode twice gives results close enough that the differences between modes are larger than the differences between runs; if not, increase the number of runs per mode and report the spread.
- The benchmark panel shows the same numbers as the exported table.

## M8 Production readiness and release (week 4)

**Depends on:** M6 and M7.

1. `M8.1` [Infra] Validate `AUTH_MODE=prod` with a real Google OAuth client, including the callback behind Nginx and token refresh.
2. `M8.2` [Infra] Run load and failure tests: concurrent sprints, a store restarting mid-sprint, RabbitMQ restarting.
3. `M8.3` [Infra] Write the operations runbook: deployment, OAuth setup, backups, and inspecting the dead-letter queue.
4. `M8.4` [KG] Run the final ablations and export the traces and comparison tables.
5. `M8.5` [FE] Final interface polish and the demo script.
6. `M8.6` [All] Update the README from "planned" to actual instructions, complete the changelog, and release `1.0.0` following [VERSIONING.md](VERSIONING.md).

**Exit check**

- A new user can sign in with Google on a production-mode deployment and complete a sprint.
- Someone who has not worked on the project can bring the stack up from the README alone.
- The demo script has been run start to finish without manual fixes.

## Assumptions to verify first

These are facts about external software that the design relies on and that have not been tested. Each is a short spike in M0 (`M0.9`). A failed assumption changes later milestones, so they come before any dependent work.

| # | Assumption | If it fails |
| :--- | :--- | :--- |
| V1 | The configured Gemini models are available to the project's API key. The TDD's `gemini-2.5-*` defaults were listed for shutdown in October 2026. | Choose current models and update TDD §3.2. |
| V2 | ADK 2.0 provides the graph workflow, join node, and route-based events as TDD §3.1 uses them. | Redesign the workflow with the constructs that exist. |
| V3 | An ADK agent can use MCP tools and `output_schema` together with the chosen model. | Split extraction into a tool-using step and a schema-constrained step. |
| V4 | ADK's MCP toolset can load `paper://` resources as described in TDD §3.2. | Expose the sections as ordinary tools instead. |
| V5 | LightRAG runs with PostgreSQL and Neo4j storages together, honours per-topic workspaces, and can be pointed at the `lightrag` schema. | Use a separate database for LightRAG. |
| V6 | LightRAG records the source document on entity nodes, and supports deleting one document by ID (decisions D-002, D-003). | Maintain the paper-to-entity mapping in PostgreSQL during ingestion. |
| V7 | RabbitMQ 4.0 accepts `x-consumer-timeout` as a per-queue argument on quorum queues (decision D-004). | Set the timeout through a policy or broker configuration. |
| V8 | ADK's database session service can be placed in the `adk` schema through connection settings. | Give ADK a dedicated database role with its own `search_path`. |

## Release cadence

Tag a minor release when a milestone's exit check passes, so there is always a known-good version to return to: `0.2.0` after M3, `0.3.0` after M4, `0.4.0` after M5, and so on, with `1.0.0` at M8.

## Deliberately deferred

These are in the TDD but should not be started until the milestone shown, even if time allows earlier:

- The LightRAG overlay on the graph canvas (M5, after the canonical graph works).
- The benchmark panel (M7).
- Production OAuth validation (M8).
- Dark mode and motion polish (M8).

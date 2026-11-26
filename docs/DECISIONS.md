# Design Decisions

Decisions that settle questions the technical design left open. Each entry records what was decided, why, and where it is specified in [TDD.md](TDD.md). Add new entries at the end; do not rewrite accepted ones, supersede them with a new entry instead.

## D-001: `task_category` is defined per topic

- **Status:** Accepted, 2026-11-26. Applied in TDD 1.1.0 (§3.3, §3.4, §5.2, §7.1).
- **Question:** Topics carry a `taxonomy_schema` for custom enums, but `PaperMatrixRow.task_category` was a hard-coded `Literal`.
- **Decision:** The allowed `task_category` values are stored per topic in `research_topics.taxonomy_schema`. New topics start with the seven default values, and `other` is always included. The worker builds the topic's row model at sprint start for constrained decoding, and `upsert_paper_matrix` validates the value against the topic's list at write time. The list is add-only once matrix rows exist. All other fields stay fixed.
- **Why:** The default values fit a few specific research areas. With a fixed enum, any other topic puts most papers in `other` and the gap heatmap carries no information.
- **Consequences:** The MCP tool's published schema declares a plain string, so the second enforcement is a runtime check. Renaming or removing a category is not supported.

## D-002: `litgraph-kg-mcp` writes the `:MENTIONS_ENTITY` bridge

- **Status:** Accepted, 2026-11-26. Applied in TDD 1.1.0 (§3.3, §4.2).
- **Question:** No server was named as the writer of the edge that links the canonical graph to the LightRAG graph.
- **Decision:** The edge belongs to the canonical layer. `litgraph-kg-mcp` writes it inside `upsert_paper_matrix`, reading LightRAG entity nodes without modifying them. Ingestion records the paper UUID on each LightRAG document so a paper's entities can be found.
- **Why:** The `:Paper` node does not exist until `upsert_paper_matrix` runs, which is always after ingestion, so `corpus-rag-mcp` would have nothing to attach to.
- **Consequences:** The bridge is derived data and can be rebuilt. A manually uploaded paper has no bridge edges until it has a matrix row. To verify during implementation: that the installed LightRAG version stores the source document on each entity node.

## D-003: Rejecting a paper removes it from LightRAG

- **Status:** Accepted, 2026-11-26. Applied in TDD 1.1.0 (§3.3, §5.2, §6.1, §7.1).
- **Question:** Rejection removed a paper from the matrix but left its content indexed for retrieval.
- **Decision:** Rejection has two stages. The reject request inserts the blocklist row, sets `papers.rejected_at`, deletes the canonical `:Paper` node, and removes the PDF. It then publishes `paper.purge`; the `ingest-worker` calls the new `delete_paper_from_lightrag` tool. LightRAG documents use a deterministic ID derived from the paper UUID.
- **Why:** Otherwise a rejected paper's claims still reach the gap analyst and the synthesis reviewer through `query_lightrag`. The grounding check only verifies `\cite` keys, so paraphrased content from a rejected paper would pass unnoticed.
- **Consequences:** Removal from LightRAG is eventual, not immediate, because LightRAG rebuilds the affected entity descriptions. The `papers` row is kept for audit and to stop the paper being fetched again.

## D-004: Sprint jobs are acknowledged at the end, with a raised timeout and a claim step

- **Status:** Accepted, 2026-11-26. Applied in TDD 1.1.0 (§6.1, §6.3).
- **Question:** A sprint can outlast RabbitMQ's default 30-minute acknowledgement timeout, which would redeliver the job and run it twice.
- **Decision:** Worker queues are declared with a one-hour consumer timeout and a delivery limit of 3. Workers acknowledge only at a final state, enforce their own 45-minute wall-clock limit, and claim the sprint in PostgreSQL before running. A redelivered sprint that is already finished is dropped; one still marked `running` was abandoned by a dead worker and is restarted.
- **Why:** This keeps the broker as the crash detector. Acknowledging on receipt would need a heartbeat column and a reaper process to find sprints stranded by a crashed worker.
- **Consequences:** A restarted sprint spends its tokens again. Handled failures are not retried automatically. To verify during implementation: the per-queue `x-consumer-timeout` argument against the RabbitMQ 4.0 documentation.

## D-005: Synthesis export is synchronous

- **Status:** Accepted, 2026-11-26. Applied in TDD 1.1.0 (§6.1, §7.1, §9.2).
- **Question:** The `synthesis.export` routing key had no queue bound to it, so those messages would have been dropped.
- **Decision:** The routing key is removed. `GET /api/v1/topics/{topic_id}/synthesis/latest/export` streams a zip built from the stored `synthesis_artifacts` row.
- **Why:** The export is a few kilobytes of text already in the database. A queue would add a consumer, a status to poll, and somewhere to store the result, for no benefit.
- **Consequences:** None beyond the new endpoint.

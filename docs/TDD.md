# Technical Design Document: LitGraph — Autonomous Literature Synthesis & Gap Mapper

| Metadata | Value |
| :--- | :--- |
| **Document ID** | `TDD-LITGRAPH-001` |
| **Version** | `1.1.0` |
| **Status** | Approved for Implementation |
| **Reference Architecture** | Adapted from Google ADK Technical Design Document Reference Architecture |
| **Core Stack** | Google ADK 2.0, FastMCP, FastAPI, PostgreSQL 18 (`pgvector` + native `uuidv7()`), Neo4j 5, LightRAG, RabbitMQ, Vite + React + Tailwind CSS + shadcn/ui, OpenTelemetry + Langfuse, Docker Compose |

---

## 1. Context, Scope & Architecture Goals

Writing the *Related Work* and *Problem Statement* chapters of a Master's thesis requires ingesting dozens of papers, reconciling heterogeneous metrics, identifying unaddressed research gaps, and producing strictly grounded LaTeX citations. Manual synthesis does not scale, while naive single-prompt RAG pipelines hallucinate citations, lose cross-session research preferences, and miss multi-hop contradictions across papers.

### 1.1 Engineering Goals

* **Autonomous Multi-Agent Orchestration:** Execute discovery, extraction, knowledge-graph gap mapping, and citation-verified LaTeX drafting across four specialized Google ADK 2.0 agents with strict tool and permission boundaries.
* **Dual-Level Knowledge Graph Retrieval:** Combine **LightRAG** (fine-grained entity/relationship indexing across paper chunks) with a deterministic **Neo4j** bibliographic taxonomy graph so agents perform both semantic multi-hop retrieval and exact structural gap queries.
* **Schema-Guaranteed Extraction:** Enforce constrained decoding (`PaperMatrixRow`, `PaperRelationEdge`) at both the LLM output layer and the MCP tool boundary.
* **Non-Blocking Asynchronous Execution:** Decouple long-running literature sprints and PDF ingestion from the web API via **RabbitMQ**, streaming live agent steps and graph deltas to an editorial-grade web studio.
* **Production-Ready Identity & Observability:** Support zero-friction local login in development and Google OAuth 2.0 (OIDC + PKCE) in production, with distributed OpenTelemetry traces flowing into **Langfuse**.

### 1.2 Non-Goals

* Bypassing publisher paywalls or scraping non-open-access PDFs outside allowlisted scholarly repositories.
* Acting as a collaborative real-time LaTeX compiler (Overleaf replacement); LitGraph exports verified `.tex` and `.bib` bundles with inline preview.

### 1.3 Mandatory Course Requirement Traceability

| Mandatory Criterion | LitGraph Architectural Implementation |
| :--- | :--- |
| **1. Multi-Agent Architecture ($\ge 3$ agents)** | 4 specialized ADK 2.0 `LlmAgent`s (`search_strategist`, `paper_extractor` fan-out pool, `gap_taxonomy_analyst`, `synthesis_reviewer`) + deterministic Python grounding router. |
| **2. Tool Integration ($\ge 3$ tools + Constrained Decoding)** | 3 isolated FastMCP servers (`academic-search-mcp`, `corpus-rag-mcp` with LightRAG, `litgraph-kg-mcp` with Neo4j & PostgreSQL 18); constrained decoding via ADK `output_schema` + FastMCP Pydantic contracts. |
| **3. Hybrid Agent Memory** | Short-term: ADK `DatabaseSessionService` + scoped `ToolContext` state + sliding-window compaction. Long-term: `PGVectorMemoryService` (project-owned ADK `BaseMemoryService` implementation over `agent_memories`; not shipped with ADK) + Neo4j/LightRAG KG + PostgreSQL 18 relational blocklist/corpus tables. |
| **4. Security & Observability Pipeline** | `GoogleADKInstrumentor` + W3C `traceparent` propagation over RabbitMQ to Langfuse; PDF prompt-injection sanitizer, SSRF allowlist, read-only MCP scopes, parameterized Cypher/SQL. |

---

## 2. High-Level System Architecture

### 2.1 System Context & Container Diagram

```mermaid
flowchart TB
    subgraph Client["Frontend SPA (Vite + React + Tailwind + shadcn/ui)"]
        UI["Editorial Research Studio<br/>Graph Canvas • Gap Matrix • LaTeX Studio"]
    end

    subgraph Edge["API & Realtime Gateway (FastAPI)"]
        API["FastAPI REST API<br/>Auth Strategy (Dev Login / Google OAuth)"]
        WS["WebSocket / SSE Event Hub"]
    end

    subgraph Messaging["Async Backbone (RabbitMQ)"]
        EX_TASK["Exchange: litgraph.tasks (topic)"]
        EX_EVT["Exchange: litgraph.events (topic)"]
        DLX["Exchange: litgraph.dlx (dead-letter)"]
    end

    subgraph Runtime["ADK 2.0 Worker Pool (Python 3.12 + aio-pika)"]
        Worker["ADK Runner + Workflow Graph"]
        A1["Search Strategist"]
        A2["Paper Extractor (Parallel Fan-Out)"]
        A3["Gap & Taxonomy Analyst"]
        A4["Synthesis Reviewer + Deterministic Router"]
        Worker --> A1 --> A2 --> A3 --> A4
        A4 -. "revise_synthesis" .-> A4
    end

    subgraph MCP["Scoped FastMCP Tool Plane (Streamable HTTP)"]
        M1["academic-search-mcp<br/>(OpenAlex, arXiv, Allowlisted PDF Fetch)"]
        M2["corpus-rag-mcp<br/>(PyMuPDF4LLM + LightRAG Engine)"]
        M3["litgraph-kg-mcp<br/>(Neo4j Taxonomy Cypher + PG18 Matrix)"]
    end

    subgraph Data["Polyglot Persistence Plane"]
        PG[("PostgreSQL 18 + pgvector<br/>App Data (UUID v7) • ADK Sessions<br/>PGVectorMemory • LightRAG KV/Vec")]
        NEO[("Neo4j 5 Community<br/>LightRAG Semantic Graph<br/>+ Canonical Paper Taxonomy Graph")]
        FS[("Artifact Volume / S3<br/>Sanitized PDFs & Exports")]
    end

    subgraph Obs["Observability Plane"]
        OTel["OpenTelemetry SDK + GoogleADKInstrumentor"]
        LF["Langfuse (Traces, Tokens, Latency, Evals)"]
    end

    UI <--> |"HTTPS REST + HttpOnly Cookies"| API
    UI <--> |"WSS Live Agent & Graph Stream"| WS
    API --> |"Publish SprintJob + traceparent"| EX_TASK
    EX_TASK --> Worker
    Worker --> |"Publish Progress Events"| EX_EVT
    EX_EVT --> WS
    EX_TASK -. "Retries Exhausted" .-> DLX

    A1 & A2 & A3 & A4 -. "Scoped McpToolset" .-> M1 & M2 & M3
    M1 --> FS
    M2 --> FS
    M2 <--> PG
    M2 <--> NEO
    M3 <--> PG
    M3 <--> NEO
    API <--> PG
    API <--> NEO
    Worker <--> PG

    API & Worker & M1 & M2 & M3 -. "OTLP Spans" .-> OTel --> LF
```

### 2.2 Complete Technology Stack & Supporting Software

| Layer | Core Selection | Supporting Libraries / Justification |
| :--- | :--- | :--- |
| **Agent Orchestration** | **Google ADK 2.0** (`google-adk`) | Graph `Workflow`, `JoinNode`, deterministic `Event(route=...)` routers, `McpToolset`, `DatabaseSessionService`. |
| **Tool Protocol** | **FastMCP 2.x** (Streamable HTTP) | Decouples tool execution, enforces per-agent `tool_filter` and read-only bearer scopes, exposes `paper://` MCP Resources. |
| **Backend API** | **FastAPI** (Uvicorn/Gunicorn, Python 3.12) | Native `async/await`, Pydantic v2 validation, OpenAPI generation, WebSockets. |
| **Relational & Vector DB** | **PostgreSQL 18** + **`pgvector`** | Native `uuidv7()` primary keys, `asyncpg`, HNSW vector search, LightRAG KV/vector/doc-status storage. |
| **ORM & Migrations** | **SQLAlchemy 2.0 (Async)** + **Alembic** | Declarative typed mappings, async session pooling, versioned schema migrations. |
| **Knowledge Graph & RAG** | **Neo4j 5.x (APOC)** + **LightRAG** | `Neo4JStorage` for dual-level semantic graph retrieval alongside canonical bibliographic taxonomy nodes; `PyMuPDF4LLM` for clean section-aware PDF-to-Markdown extraction. |
| **Message Queue** | **RabbitMQ 4.x** | `aio-pika` (or `FastStream`) for reliable task dispatch, dead-letter queues, backpressure on PDF fan-out, and event broadcast to WebSocket hubs. |
| **Authentication** | **Pluggable Auth Service** | Dev: Argon2id (`pwdlib`) local login. Prod: Google OAuth 2.0 / OIDC with PKCE (`Authlib`). Unified `PyJWT` (RS256/HS256) in `HttpOnly` cookies. |
| **Frontend** | **Vite 6 + React 19 + TypeScript + Tailwind CSS v4 + shadcn/ui** | TanStack Query v5, Zustand, **Cytoscape.js** or **`react-force-graph-2d`** (Neo4j visualization), TanStack Table v8, Recharts, CodeMirror 6 + KaTeX (LaTeX studio), Framer Motion, Lucide icons. |
| **Observability** | **OpenTelemetry + Langfuse** | `openinference-instrumentation-google-adk`, `opentelemetry-instrumentation-fastapi`, `opentelemetry-instrumentation-aio-pika`. |
| **Containerization** | **Docker & Docker Compose** | Multi-stage builds with `uv` (Python) and `pnpm` (Node 22) + Nginx Alpine reverse proxy. |

---

## 3. Multi-Agent Orchestration & MCP Architecture (Google ADK 2.0)

### 3.1 ADK 2.0 Workflow Graph & Execution Flow

Each research sprint runs inside an ADK Worker process consuming a `SprintTaskMessage` from RabbitMQ.

```mermaid
stateDiagram-v2
    [*] --> SearchStrategist: node_input(topic, user_prefs, blocklist)
    SearchStrategist --> CandidateGate: SearchPlan(candidate_dois)
    CandidateGate --> PaperExtractorFanOut: N <= 10 parallel workers
    PaperExtractorFanOut --> ExtractionJoin: JoinNode aggregates PaperMatrixRows
    ExtractionJoin --> CompactionHook: after_agent_callback updates session:sprint_summary
    CompactionHook --> GapTaxonomyAnalyst: Query Neo4j + LightRAG (global/hybrid)
    GapTaxonomyAnalyst --> SynthesisReviewer: GapAnalysisReport + Verified Matrix
    SynthesisReviewer --> GroundingRouter: LaTeXSynthesisBundle
    GroundingRouter --> SynthesisReviewer: ungrounded citations & retries < 3 [Event(route="revise_synthesis")]
    GroundingRouter --> CommitMemory: 100% citations verified [Event(route="finalize")]
    CommitMemory --> [*]: Persist PGVectorMemory + Emit SprintCompleted
```

`CandidateGate` is a deterministic Python node, not an agent. For each candidate it calls `download_open_pdf`, inserts the `papers` row (`pdf_sha256`, `artifact_uri`, `lightrag_doc_status = 'pending'`), and fans out only the papers whose PDF was fetched. No LLM agent holds the download tool: the read-only scope of `search_strategist` on `academic-search-mcp` covers the three search tools only.

### 3.2 Specialist Agent Contracts & Permission Boundaries

| Agent | Model Default | MCP Toolsets & Permissions | Constrained Output | Tool Call Guardrails |
| :--- | :--- | :--- | :--- | :--- |
| **`search_strategist`** | `gemini-2.5-flash` | `academic-search-mcp` (RO), `litgraph-kg-mcp` (RO: `get_corpus_blocklist`) + `preload_memory` | `SearchPlan` | Max 3 external search calls per sprint; strips DOIs already in `papers` or `rejected_papers`. |
| **`paper_extractor`** | `gemini-2.5-flash` | `corpus-rag-mcp` (RW: `ingest_pdf_to_lightrag`, `query_lightrag`, `LoadMcpResourceTool`), `litgraph-kg-mcp` (RW: `upsert_paper_matrix`, `upsert_paper_edge`) | `PaperMatrixRow` | Must cite verbatim `evidence_quote`; PDF text wrapped in untrusted XML tags via `after_tool_callback`. |
| **`gap_taxonomy_analyst`** | `gemini-2.5-pro` | `corpus-rag-mcp` (RO: `query_lightrag` in `global`/`hybrid` mode), `litgraph-kg-mcp` (RO: `query_coverage_matrix`, `find_contradictions`) | `GapAnalysisReport` | Strictly read-only; no raw Cypher or SQL permitted—only templated analytical MCP tools. |
| **`synthesis_reviewer`** | `gemini-2.5-pro` | `litgraph-kg-mcp` (RO: `get_verified_papers_for_topic`, `export_bibtex`), `corpus-rag-mcp` (RO) | `LaTeXSynthesisBundle` | Output validated by deterministic Python `GroundingRouter` comparing every `\cite{key}` against PostgreSQL/Neo4j IDs. |

Model IDs are configuration, not constants: read them from settings (`MODEL_FAST`, `MODEL_REASONING`). Google's deprecation page has listed `gemini-2.5-flash` and `gemini-2.5-pro` for shutdown on 16 October 2026, so confirm availability and substitute the current Flash-tier and Pro-tier models before implementation.

### 3.3 Scoped FastMCP Server Contracts

All three MCP servers expose **Streamable HTTP** endpoints on the internal `app_net` Docker network and validate `Authorization: Bearer <service-token>`. The role (`readonly` or `readwrite`) is derived server-side from which token was presented; a client-supplied role header is never trusted.

**Identifier convention:** in tool arguments and `paper://` URIs, `paper_id` is the `papers.id` UUID. DOIs and arXiv IDs contain `/` and `:`, so they do not fit a single URI or URL path segment. The canonical DOI/arXiv ID travels only inside payloads (`PaperMatrixRow.paper_id`, `PaperRelationEdge.source_paper_id` / `target_paper_id`) and in `papers.canonical_id`.

1. **`academic-search-mcp` (Port `8001`):**
   * `search_openalex(query, year_from, limit)` — Returns normalized DOI, arXiv ID, title, authors, venue, citation count, open-access PDF URL.
   * `search_arxiv(query, categories, limit)` — Preprint discovery and BibTeX retrieval.
   * `snowball_citations(doi, direction, limit)` — 1-hop references/citations traversal.
   * `download_open_pdf(doi, pdf_url)` — Enforces HTTPS academic host allowlist (`arxiv.org`, `aclanthology.org`, `openreview.net`, `semanticscholar.org`, `proceedings.mlr.press`), checks `Content-Type: application/pdf` and max size (`25 MB`), writes to the shared artifact volume (mounted read-only into `corpus-rag-mcp`).
2. **`corpus-rag-mcp` (Port `8002` — LightRAG Integration):**
   * `ingest_pdf_to_lightrag(topic_id, paper_id, pdf_path)` — Parses PDF via `PyMuPDF4LLM` into section-structured Markdown, extracts Abstract/Methods/Results/Limitations into cached MCP Resources, and inserts into LightRAG under the topic's workspace (§4.1). The LightRAG document ID and source path are derived from the `papers.id` UUID, so a paper's document can later be deleted and its entities traced back to it.
   * `query_lightrag(topic_id, query, mode: Literal["local", "global", "hybrid", "mix"], top_k)` — Executes dual-level LightRAG retrieval combining Neo4j graph neighborhoods with PostgreSQL `pgvector` embeddings.
   * `delete_paper_from_lightrag(topic_id, paper_id)` — Deletes the paper's document from LightRAG by its deterministic document ID, which also rebuilds the entities and relations it contributed to. Read-write scope; called only by the `ingest-worker` when a paper is rejected (§6.1), never exposed to an agent.
   * **MCP Resources (`use_mcp_resources=True`):** `paper://{paper_id}/abstract`, `paper://{paper_id}/methods`, `paper://{paper_id}/limitations`, `paper://{paper_id}/tables`.
3. **`litgraph-kg-mcp` (Port `8003` — Neo4j + PostgreSQL 18):**
   * `get_corpus_blocklist(user_id, topic_id)` — Returns ingested and rejected DOIs.
   * `upsert_paper_matrix(topic_id, row: PaperMatrixRow)` — Persists the structured taxonomy row to PostgreSQL 18, then `MERGE`s canonical `:Paper`, `:Dataset`, `:Metric`, `:Method` nodes in Neo4j. The two stores share no transaction, so the tool is idempotent and safe to retry after a partial failure. It rejects a `task_category` that is not in the topic's `taxonomy_schema` (§3.4), and after the `:Paper` node exists it `MERGE`s the `:MENTIONS_ENTITY` bridge edges to that paper's LightRAG entities (§4.2).
   * `upsert_paper_edge(topic_id, edge: PaperRelationEdge)` — Writes typed `:EXTENDS | :OUTPERFORMS | :CONTRADICTS | :EVALUATES_ON` relationship with `evidence_quote` and `confidence` into Neo4j.
   * `query_coverage_matrix(topic_id, row_dim, col_dim)` — Executes parameterized Cypher/SQL cross-tabulation returning populated cells and zero-count research gaps.
   * `find_contradictions(topic_id)` — Queries Neo4j for `:CONTRADICTS` subgraphs and metric discrepancies on shared `:Dataset` nodes.
   * `get_verified_papers_for_topic(topic_id)` — Returns the non-rejected papers that have a matrix row, with their `bibtex_key`s; the same set `GroundingRouter` verifies `\cite{key}` against.
   * `export_bibtex(topic_id, bibtex_keys)` — Returns BibTeX entries for the given verified keys.

### 3.4 Constrained Decoding Schema (`PaperMatrixRow` & `PaperRelationEdge`)

```python
from enum import Enum
from typing import List, Literal, Sequence
from pydantic import BaseModel, Field, create_model

DEFAULT_TASK_CATEGORIES = (
    "retrieval_rag",
    "diffusion_lm",
    "flow_matching",
    "multi_agent",
    "code_security",
    "speech_audio",
    "other",
)


class ModalityEnum(str, Enum):
    TEXT = "text"
    VISION = "vision"
    AUDIO = "audio"
    MULTIMODAL = "multimodal"
    GRAPH = "graph"
    CODE = "code"


class RelationType(str, Enum):
    EXTENDS = "EXTENDS"
    OUTPERFORMS = "OUTPERFORMS"
    CONTRADICTS = "CONTRADICTS"
    EVALUATES_ON = "EVALUATES_ON"


class PaperMatrixRow(BaseModel):
    paper_id: str = Field(description="Canonical DOI or arXiv ID")
    bibtex_key: str = Field(pattern=r"^[a-zA-Z0-9_:-]{3,64}$")
    title: str = Field(min_length=5, max_length=400)
    year: int = Field(ge=1990, le=2027)
    venue: str = Field(max_length=160)
    task_category: str = Field(max_length=64, description="One of the topic's task categories")
    modality: ModalityEnum
    architecture_family: str = Field(max_length=120)
    datasets: List[str] = Field(min_length=1, max_length=15)
    primary_metrics: List[str] = Field(min_length=1, max_length=10)
    reported_limitations: List[str] = Field(min_length=1, max_length=10)
    evidence_quote: str = Field(min_length=25, max_length=600)


class PaperRelationEdge(BaseModel):
    source_paper_id: str
    target_paper_id: str
    relation: RelationType
    evidence_quote: str = Field(min_length=20, max_length=500)
    confidence: float = Field(ge=0.0, le=1.0)


def paper_matrix_row_for(categories: Sequence[str]) -> type[PaperMatrixRow]:
    """Build the per-topic row model used as the extractor's output_schema."""
    allowed = tuple(dict.fromkeys([*categories, "other"]))
    return create_model(
        "TopicPaperMatrixRow",
        __base__=PaperMatrixRow,
        task_category=(Literal[allowed], ...),
    )
```

`task_category` is the one per-topic field; every other field is fixed. The allowed values are stored in `research_topics.taxonomy_schema`, default to `DEFAULT_TASK_CATEGORIES` for a new topic, and always include `other`. Enforcement happens twice:

* **LLM output layer:** at sprint start the worker builds the topic's model with `paper_matrix_row_for(...)` and uses it as the `paper_extractor` `output_schema`, so constrained decoding only offers that topic's values.
* **MCP tool boundary:** the published tool schema can only declare a string, so `upsert_paper_matrix` loads the topic's list and rejects any other value at write time.

A topic's list is add-only once matrix rows exist. Renaming or removing a value would require migrating stored rows and `:TaxonomyCategory` nodes, which is out of scope.

---

## 4. Knowledge Graph & Dual-Level Retrieval Architecture (Neo4j + LightRAG)

### 4.1 Production LightRAG Storage Configuration

File-based defaults (`NetworkXStorage`, `NanoVectorDBStorage`) are prohibited outside unit tests. LightRAG runs in production mode inside `corpus-rag-mcp`, delegating graph storage to **Neo4j** and key-value, vector, and document-status storage to **PostgreSQL 18**:

```env
LIGHTRAG_KV_STORAGE=PGKVStorage
LIGHTRAG_VECTOR_STORAGE=PGVectorStorage
LIGHTRAG_DOC_STATUS_STORAGE=PGDocStatusStorage
LIGHTRAG_GRAPH_STORAGE=Neo4JStorage
```

Each thesis topic is logically isolated using LightRAG's `workspace` parameter (`workspace=f"topic_{topic_id.hex}"`, stored in `research_topics.neo4j_workspace`), which maps to isolated Neo4j node labels and partitioned PostgreSQL workspace keys. Use the full hex: the first 12 hex digits of a UUID v7 are only its millisecond timestamp, so a truncated prefix would put two topics created in the same millisecond into one workspace.

### 4.2 Dual-Layer Neo4j Graph Model

To avoid conflict between LightRAG's unsupervised entity extraction and LitGraph's structured taxonomy analysis, Neo4j hosts two cleanly separated yet bridged subgraphs:

```mermaid
graph LR
    subgraph Canonical["Canonical Taxonomy Layer (Managed by litgraph-kg-mcp)"]
        P1(["Paper<br/>doi, bibtex_key, year"])
        P2(["Paper<br/>doi, bibtex_key, year"])
        D1(["Dataset<br/>name, modality"])
        M1(["Metric<br/>name"])
        T1(["TaxonomyCategory<br/>label"])
        P1 -- ":EXTENDS {evidence_quote}" --> P2
        P1 -- ":CONTRADICTS {confidence}" --> P2
        P1 -- ":EVALUATES_ON {score}" --> D1
        P1 -- ":MEASURES" --> M1
        P1 -- ":IN_CATEGORY" --> T1
    end

    subgraph Semantic["LightRAG Semantic Layer (Managed by corpus-rag-mcp)"]
        E1(["base / topic_xxx<br/>Entity: Discrete Diffusion"])
        E2(["base / topic_xxx<br/>Entity: Score Entropy"])
        E1 -- ":DIRECTED {weight, description}" --> E2
    end

    P1 -. ":MENTIONS_ENTITY" .-> E1
```

* **LightRAG (`local`, `global`, `hybrid`, `mix` modes):** Excels at open-ended conceptual discovery (for example, identifying papers that implicitly struggle with exposure bias across discrete tokens even when they use differing terminology).
* **Canonical Taxonomy Layer:** Guarantees deterministic gap matrices, exact citation verification, and clean interactive graph exploration without noisy auto-extracted nodes overwhelming the frontend.
* **Bridge ownership:** each server writes only the nodes it owns. The `:MENTIONS_ENTITY` edge belongs to the canonical layer and is written by `litgraph-kg-mcp` inside `upsert_paper_matrix`, because the `:Paper` node does not exist until that call and ingestion always precedes it. `litgraph-kg-mcp` finds the paper's entities through the paper UUID that ingestion records on each LightRAG document, and it reads LightRAG nodes without ever modifying them. The bridge is derived data and can be rebuilt at any time.

### 4.3 Neo4j Constraints & Indexes (Applied on Startup)

```cypher
CREATE CONSTRAINT paper_unique_topic_doi IF NOT EXISTS
FOR (p:Paper) REQUIRE (p.topic_id, p.paper_id) IS UNIQUE;

CREATE CONSTRAINT dataset_unique_name IF NOT EXISTS
FOR (d:Dataset) REQUIRE (d.topic_id, d.canonical_name) IS UNIQUE;

CREATE INDEX paper_year_idx IF NOT EXISTS FOR (p:Paper) ON (p.topic_id, p.year);

CREATE FULLTEXT INDEX paper_fulltext_idx IF NOT EXISTS
FOR (p:Paper) ON EACH [p.title, p.architecture_family, p.abstract];
```

---

## 5. Data Architecture: PostgreSQL 18, SQLAlchemy 2.0, Alembic & UUID v7

### 5.1 PostgreSQL 18 & Native `uuidv7()` Strategy

PostgreSQL 18 ships with native `uuidv7()` generation and `uuid_extract_timestamp(uuid)` directly in core—requiring zero third-party UUID extensions. Every primary key across LitGraph uses native `UUID` columns defaulted to `uuidv7()`:

* **B-Tree Index Locality:** Monotonically increasing 48-bit millisecond timestamps eliminate random page splits associated with UUID v4.
* **Cursor Pagination:** Chronological keyset pagination (`WHERE id < :cursor ORDER BY id DESC LIMIT 25`) works natively on primary keys without composite `(created_at, id)` indexes.
* **Schema Isolation:** PostgreSQL hosts three logical schemas inside one database (`litgraph` for application tables managed by Alembic, `adk` for Google ADK `DatabaseSessionService`, and `lightrag` for LightRAG's `PGKVStorage`/`PGVectorStorage`/`PGDocStatusStorage`) so Alembic autogenerate never interferes with third-party tables. Neither library schema-qualifies its tables, and PostgreSQL's default `search_path` is `"$user", public`: with the default role `litgraph` that resolves to the `litgraph` schema, so ADK and LightRAG tables would be created inside the Alembic-managed schema and autogenerate would propose dropping them. The init script (§11.5) therefore resets the database default to `public`, and each library connects with an explicit `search_path` (`adk` for ADK, e.g. `connect_args={"server_settings": {"search_path": "adk"}}`; `lightrag, public` for LightRAG, which needs `public` for the `vector` type), set per connection or through a dedicated login role with `ALTER ROLE ... SET search_path`.

### 5.2 Entity-Relationship Diagram (PostgreSQL 18 — `litgraph` Schema)

```mermaid
erDiagram
    USERS ||--o{ USER_IDENTITIES : "authenticates via"
    USERS ||--o{ REFRESH_TOKENS : "holds"
    USERS ||--o{ RESEARCH_TOPICS : "owns"
    RESEARCH_TOPICS ||--o{ SPRINTS : "executes"
    RESEARCH_TOPICS ||--o{ PAPERS : "curates"
    RESEARCH_TOPICS ||--o{ REJECTED_PAPERS : "excludes"
    RESEARCH_TOPICS ||--o{ SYNTHESIS_ARTIFACTS : "produces"
    SPRINTS ||--o{ SPRINT_EVENTS : "emits"
    PAPERS ||--o| PAPER_MATRIX_ROWS : "extracted into"
    USERS ||--o{ AGENT_MEMORIES : "long-term recall"

    USERS {
        uuid id PK "DEFAULT uuidv7()"
        citext email UK
        varchar display_name
        varchar avatar_url
        varchar password_hash "Nullable (dev mode only)"
        varchar role "researcher | admin"
        jsonb preferences "LaTeX style, citation format"
        timestamptz created_at
    }

    USER_IDENTITIES {
        uuid id PK "DEFAULT uuidv7()"
        uuid user_id FK
        varchar provider "local | google"
        varchar provider_subject UK
        timestamptz last_login_at
    }

    REFRESH_TOKENS {
        uuid id PK "DEFAULT uuidv7()"
        uuid user_id FK
        uuid family_id "Rotation chain, for reuse detection"
        varchar token_hash UK "SHA-256, never the raw token"
        timestamptz expires_at
        timestamptz revoked_at "Nullable"
        timestamptz created_at
    }

    RESEARCH_TOPICS {
        uuid id PK "DEFAULT uuidv7()"
        uuid user_id FK
        varchar title
        text research_question
        jsonb taxonomy_schema "task_category values, add-only"
        varchar neo4j_workspace UK
        timestamptz created_at
    }

    SPRINTS {
        uuid id PK "DEFAULT uuidv7()"
        uuid topic_id FK
        uuid user_id FK
        varchar status "queued|running|completed|failed"
        varchar ablation_mode "full_mas|single_agent|..."
        varchar adk_session_id
        varchar langfuse_trace_id
        jsonb config_snapshot
        int total_tokens
        int latency_ms
        timestamptz started_at
        timestamptz finished_at
    }

    SPRINT_EVENTS {
        uuid id PK "DEFAULT uuidv7()"
        uuid sprint_id FK
        varchar agent_name
        varchar event_type "step|tool_call|extraction|router|error"
        jsonb payload
        timestamptz created_at
    }

    PAPERS {
        uuid id PK "DEFAULT uuidv7()"
        uuid topic_id FK
        varchar canonical_id "DOI or arXiv ID"
        varchar bibtex_key
        varchar title
        int year
        varchar venue
        varchar pdf_sha256
        varchar artifact_uri
        varchar lightrag_doc_status "pending|indexed|failed|purged"
        timestamptz rejected_at "Nullable"
        timestamptz created_at
    }

    PAPER_MATRIX_ROWS {
        uuid id PK "DEFAULT uuidv7()"
        uuid paper_id FK
        varchar task_category
        varchar modality
        varchar architecture_family
        jsonb datasets
        jsonb primary_metrics
        jsonb reported_limitations
        text evidence_quote
        int schema_retries
        timestamptz extracted_at
    }

    REJECTED_PAPERS {
        uuid id PK "DEFAULT uuidv7()"
        uuid topic_id FK
        varchar canonical_id
        text reason
        uuid rejected_by FK
        timestamptz created_at
    }

    SYNTHESIS_ARTIFACTS {
        uuid id PK "DEFAULT uuidv7()"
        uuid topic_id FK
        uuid sprint_id FK
        int version
        text related_work_tex
        text comparison_table_tex
        text references_bib
        jsonb grounding_audit "verified_keys, coverage_pct"
        timestamptz created_at
    }

    AGENT_MEMORIES {
        uuid id PK "DEFAULT uuidv7()"
        uuid user_id FK
        uuid topic_id FK
        varchar memory_type "preference|decision|finding"
        text content
        vector embedding "vector(768) HNSW"
        jsonb metadata
        timestamptz created_at
    }
```

### 5.3 SQLAlchemy 2.0 Base Mixin & Alembic Isolation

```python
from datetime import datetime
from uuid import UUID
from sqlalchemy import DateTime, MetaData, func, text
from sqlalchemy.dialects.postgresql import UUID as PG_UUID
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

LITGRAPH_METADATA = MetaData(schema="litgraph")


class Base(DeclarativeBase):
    metadata = LITGRAPH_METADATA


class UUIDv7TimestampMixin:
    id: Mapped[UUID] = mapped_column(
        PG_UUID(as_uuid=True),
        primary_key=True,
        server_default=text("uuidv7()"),
    )
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        server_default=func.now(),
        nullable=False,
    )
```

In `alembic/env.py`, configure `include_schemas=True`, `version_table_schema="litgraph"`, and filter `include_object` strictly to `schema == "litgraph"` so Alembic migrations execute cleanly alongside ADK's `adk` schema and LightRAG's `lightrag` schema.

---

## 6. Asynchronous Execution & RabbitMQ Messaging Architecture

### 6.1 Exchange & Queue Topology

| Exchange / Queue | Type | Routing Key Pattern | Purpose |
| :--- | :--- | :--- | :--- |
| `litgraph.tasks` | `topic` (durable) | `sprint.start`, `paper.ingest`, `paper.purge` | Dispatches long-running ADK sprints, manual PDF uploads, and LightRAG purges of rejected papers to worker pools. |
| `q.adk.sprints` | Quorum Queue | Bound to `sprint.start` | Consumed by ADK Workers (`prefetch_count=2` to prevent memory pressure during parallel PDF extraction). |
| `q.lightrag.ingest` | Quorum Queue | Bound to `paper.ingest` | Dedicated queue for user-uploaded PDFs parsed into LightRAG without blocking active sprints. The API writes the upload to the artifact volume; the `ingest-worker` service consumes the queue and calls `ingest_pdf_to_lightrag`. |
| `q.lightrag.purge` | Quorum Queue | Bound to `paper.purge` | Consumed by the `ingest-worker`, which calls `delete_paper_from_lightrag` for a rejected paper and then sets `papers.lightrag_doc_status = 'purged'`. |
| `litgraph.events` | `topic` (durable) | `sprint.{sprint_id}.*` | Real-time lifecycle events published by ADK callbacks and consumed by FastAPI WebSocket hubs. |
| `litgraph.dlx` / `q.deadletter` | `direct` | `deadletter` | Captures jobs that exceed the delivery limit of 3 (§6.3) for inspection. |

### 6.2 Message Envelope & W3C Trace Propagation

Every RabbitMQ message carries W3C `traceparent` headers so Langfuse merges the initial FastAPI `POST /sprints` request, the RabbitMQ enqueue/dequeue latency, the entire ADK agent execution tree, and downstream MCP calls into **one unified distributed trace**:

```json
{
  "message_id": "019ab412-9c10-7b23-891f-4c2208f0a112",
  "sprint_id": "019ab412-9c0e-7001-a123-778899aabbcc",
  "topic_id": "019ab100-221a-7800-8000-001122334455",
  "user_id": "019aa001-0000-7000-8000-000000000001",
  "ablation_mode": "full_mas",
  "focus_prompt": "Compare discrete flow matching vs masked diffusion for text generation since 2023",
  "max_papers": 12,
  "year_from": 2022,
  "trace_headers": {
    "traceparent": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01"
  }
}
```

### 6.3 Delivery Semantics for Long-Running Jobs

A sprint can run longer than RabbitMQ's default 30-minute consumer acknowledgement timeout, after which the broker closes the channel and redelivers the message. The worker queues are therefore configured so that the broker timeout never fires during normal work, and so that a redelivery is always safe:

* **Queue arguments:** `q.adk.sprints`, `q.lightrag.ingest`, and `q.lightrag.purge` are declared with `x-consumer-timeout: 3600000` (1 hour), `x-delivery-limit: 3`, and `x-dead-letter-exchange: litgraph.dlx`.
* **Acknowledge at the end:** a worker acknowledges only when the job has reached a final state, so a worker crash closes its channel and the broker redelivers the job to another worker.
* **Wall-clock limit:** a sprint that has run for 45 minutes is cancelled by its own worker, marked `failed`, and acknowledged. Handled failures inside the workflow are treated the same way: mark `failed`, acknowledge, no automatic retry. Only the death of a worker causes a redelivery.
* **Claim before running:** on receipt the worker claims the sprint in PostgreSQL.

  ```sql
  UPDATE litgraph.sprints
     SET status = 'running', started_at = now()
   WHERE id = :sprint_id AND status IN ('queued', 'running')
  RETURNING id;
  ```

  If no row is returned the sprint is already `completed` or `failed`, and the message is acknowledged and dropped. A sprint that is still `running` when its message is redelivered was abandoned by a dead worker, so the new worker restarts it from the beginning with a fresh ADK session. This is safe because every MCP write is an idempotent upsert, at the cost of spending the sprint's tokens again.

---

## 7. API Contract Specification (FastAPI)

### 7.1 Endpoint Inventory

| Group | Method & Path | Description |
| :--- | :--- | :--- |
| **Auth (Dev)** | `POST /api/v1/auth/dev/login` | Email/password login enabled **only** when `AUTH_MODE=dev`. Sets `HttpOnly` JWT cookies. |
| **Auth (Prod)** | `GET /api/v1/auth/google/login` | Redirects to Google OAuth 2.0 consent screen with PKCE challenge + signed CSRF `state`. |
| **Auth (Prod)** | `GET /api/v1/auth/google/callback` | Exchanges authorization code, validates Google ID token via JWKS, upserts user, sets cookies. |
| **Auth (Shared)** | `POST /api/v1/auth/refresh`, `POST /api/v1/auth/logout`, `GET /api/v1/auth/me` | Silent cookie token rotation, revocation, and current user profile. |
| **Topics** | `GET/POST /api/v1/topics`, `PATCH /api/v1/topics/{topic_id}` | Create/manage thesis topics and their `task_category` list (add-only once matrix rows exist, §3.4). |
| **Sprints** | `POST /api/v1/topics/{topic_id}/sprints` | Enqueues an autonomous ADK sprint via RabbitMQ; returns `202 Accepted` + `sprint_id`. |
| **Sprints** | `GET /api/v1/sprints/{sprint_id}` | Returns sprint metrics, Langfuse trace URL, and event log. |
| **Papers** | `GET /api/v1/topics/{topic_id}/papers`, `POST .../papers/upload` | Paginated matrix rows (UUID v7 cursor) and manual PDF ingestion. |
| **Papers** | `POST /api/v1/topics/{topic_id}/papers/{paper_id}/reject` | `paper_id` is the `papers.id` UUID (a DOI contains `/` and cannot be a path segment). Within the request: inserts the `rejected_papers` row, sets `papers.rejected_at`, deletes the canonical `:Paper` node with its edges (parameterized Cypher template), and removes the PDF from the artifact volume, so the matrix, heatmap, and citation check exclude the paper at once. It then publishes `paper.purge` so the paper's content is removed from LightRAG in the background; until that completes, `query_lightrag` may still return it. |
| **Graph & Gaps** | `GET /api/v1/topics/{topic_id}/graph` | Returns combined Neo4j canonical + optional LightRAG semantic subgraph for canvas rendering. |
| **Graph & Gaps** | `GET /api/v1/topics/{topic_id}/gaps` | Returns cross-tab coverage heatmap (method vs. dataset) and `:CONTRADICTS` clusters. |
| **Synthesis** | `GET /api/v1/topics/{topic_id}/synthesis/latest` | Returns `related_work.tex`, `comparison_table.tex`, `references.bib`, and grounding audit JSON. |
| **Synthesis** | `GET /api/v1/topics/{topic_id}/synthesis/latest/export` | Streams a `.zip` of `related_work.tex`, `comparison_table.tex`, and `references.bib`, built synchronously from the stored `synthesis_artifacts` row. |
| **Realtime** | `WS /ws/sprints/{sprint_id}` | Authenticated WebSocket streaming live agent spans, newly extracted rows, and graph node deltas. |

### 7.2 Key Payload Contracts

**`POST /api/v1/topics/{topic_id}/sprints` (Request -> `202 Accepted`):**

```json
{
  "focus_prompt": "Compare discrete flow matching vs masked diffusion for text generation since 2023",
  "max_papers": 10,
  "year_from": 2023,
  "ablation_mode": "full_mas"
}
```

```json
{
  "sprint_id": "019ab412-9c0e-7001-a123-778899aabbcc",
  "status": "queued",
  "ws_url": "/ws/sprints/019ab412-9c0e-7001-a123-778899aabbcc",
  "langfuse_trace_id": "4bf92f3577b34da6a3ce929d0e0e4736"
}
```

**`GET /api/v1/topics/{topic_id}/graph?include_lightrag=true` (Response):**

```json
{
  "nodes": [
    {
      "id": "paper:arXiv:2402.04997",
      "layer": "canonical",
      "type": "Paper",
      "label": "SEDD (Lou et al., 2024)",
      "meta": {
        "year": 2024,
        "category": "diffusion_lm",
        "bibtex_key": "lou2024sedd"
      }
    },
    {
      "id": "entity:score_entropy",
      "layer": "lightrag",
      "type": "Concept",
      "label": "Score Entropy",
      "meta": {
        "degree": 14
      }
    }
  ],
  "edges": [
    {
      "id": "edge:019ab415-4a10-7001-9000-001122334455",
      "source": "paper:arXiv:2406.07524",
      "target": "paper:arXiv:2402.04997",
      "relation": "OUTPERFORMS",
      "confidence": 0.94,
      "evidence_quote": "MDLM achieves 14% lower perplexity on OpenWebText compared to SEDD Absorb..."
    }
  ]
}
```

---

## 8. Dual-Mode Authentication & Security Architecture

### 8.1 Pluggable Auth Strategy (`AUTH_MODE=dev` vs. `AUTH_MODE=prod`)

Both modes share the exact same FastAPI `get_current_user` dependency, JWT verification logic, and cookie security flags—only the credential verification entry point switches at startup:

```mermaid
flowchart LR
    Req["Frontend Auth Request"] --> Mode{"AUTH_MODE env"}
    Mode -- "dev" --> Dev["POST /auth/dev/login<br/>Verify Argon2id password<br/>(Auto-seeded demo user)"]
    Mode -- "prod" --> Prod["GET /auth/google/login -> callback<br/>Google OAuth 2.0 + PKCE (Authlib)<br/>Verify OIDC ID Token via Google JWKS"]
    Dev --> Issue["Issue Signed JWT Access (15m)<br/>+ Rotating Refresh Token (7d)<br/>Set HttpOnly, SameSite=Lax Cookies"]
    Prod --> Issue
```

* **Fail-Safe Guard:** If `APP_ENV=production` and `AUTH_MODE=dev`, FastAPI aborts startup (`RuntimeError`) so local password auth can never accidentally ship to production. Furthermore, `/api/v1/auth/dev/login` is not registered on the router at all when `AUTH_MODE=prod`.
* **CSRF Protection:** State-changing endpoints validate `Origin` / `Referer` plus a double-submit CSRF token header (`X-CSRF-Token`) alongside `SameSite=Lax` cookies.

### 8.2 Agentic & Infrastructure Security Controls

1. **Untrusted PDF Prompt-Injection Isolation:** An ADK `after_tool_callback` strips invisible Unicode control characters, scans for common override directives, and encapsulates retrieved LightRAG chunks inside `<untrusted_paper_excerpt paper_id="...">` boundaries with explicit system-prompt instructions to treat content purely as data.
2. **SSRF & File Boundary Enforcement:** `academic-search-mcp` validates outbound PDF downloads against an explicit domain allowlist, blocks RFC 1918 / link-local IP resolution after DNS lookup, repeats both checks on every redirect hop, and writes PDFs to a non-executable volume mounted read-only into `corpus-rag-mcp`.
3. **Least-Privilege MCP Tokens:** Read-only agents (`search_strategist`, `gap_taxonomy_analyst`, `synthesis_reviewer`) authenticate with `MCP_KG_READ_TOKEN`, which `litgraph-kg-mcp` enforces by rejecting mutating tool invocations with `403 Forbidden`.
4. **Parameterized Graph & SQL Queries:** Neither agents nor users ever supply raw Cypher or SQL strings; all queries are precompiled templates using Neo4j driver parameters and SQLAlchemy bound parameters.

---

## 9. Frontend Architecture & Aesthetic Design System

### 9.1 Visual Design Direction: "Editorial Academic Studio"

To avoid a generic dark-neon dashboard look, LitGraph adopts a calm, high-precision **scholarly publication aesthetic** built with **Tailwind CSS v4** and **shadcn/ui**:

* **Color Palette:**
  * *Light Mode (Default):* Warm archival paper canvas (`#FAF9F6`), crisp elevated cards (`#FFFFFF`) with hairline borders (`#E7E5E4`), deep ink typography (`#18181B`), muted stone secondary text (`#57534E`), editorial terracotta primary accent (`#C2410C` / `#B45309`) for active actions and research gaps, and muted indigo (`#3730A3`) for verified citations.
  * *Dark Mode:* Deep studio slate (`#0F1115`), elevated charcoal surfaces (`#171A21`), warm ivory text (`#F4F4F0`), soft amber/terracotta highlights.
* **Typography Pairing:**
  * UI Controls & Tables: `Inter` / `Plus Jakarta Sans` (`tabular-nums` for metrics, years, and token counts).
  * Manuscript & Abstract Previews: `Newsreader` or `Source Serif 4` for comfortable long-form reading.
  * LaTeX, BibTeX & Evidence Anchors: `JetBrains Mono`.
* **Motion & Polish:** Subtle Framer Motion layout transitions (`150–220ms` ease-out) when opening the evidence side-drawer, smooth live node entry on the graph canvas, and non-intrusive toast notifications for WebSocket milestones.

### 9.2 Core Workspace Views

1. **Command Header & Live Sprint Rail:**
   * Minimalist top bar with Topic switcher, "New Research Sprint" modal (prompt, year range, max papers, ablation mode toggle), live OTel telemetry pill (active agent, tokens burned, elapsed time, direct deep-link to Langfuse trace), and user avatar/auth badge.
2. **View 1 — Interactive Knowledge Graph Explorer (`Cytoscape.js` / `react-force-graph-2d`):**
   * Full-bleed canvas toggling between **Canonical Paper Graph** and **LightRAG Semantic Overlay**.
   * Color-coded nodes by `task_category`; edge styles distinguish `:EXTENDS` (solid slate), `:OUTPERFORMS` (emerald arrow), and `:CONTRADICTS` (dashed terracotta).
   * Clicking any node or edge opens a right-hand **Provenance Sheet** (`shadcn/ui Sheet`) showing metadata, verbatim `evidence_quote`, and a one-click "Reject Paper" button persisted to the long-term blocklist.
3. **View 2 — Structured Comparison Matrix & Gap Heatmap (`TanStack Table` + `Recharts`):**
   * Filterable, sortable literature table displaying constrained `PaperMatrixRow` attributes with inline badge pills for modalities, datasets, and limitations.
   * Split toggle to a **2D Gap Coverage Heatmap** (Architecture Family vs. Benchmark Dataset) highlighting empty zero-paper intersections as thesis gap candidates.
4. **View 3 — Grounded LaTeX Synthesis Studio (`CodeMirror 6` + `KaTeX`):**
   * Dual-pane editor showing generated `related_work.tex` and `comparison_table.tex` alongside a formatted academic preview.
   * Clicking any `\cite{bibtex_key}` displays the verified status badge (`100% Grounded`) and opens the supporting PDF quote. One-click copy or `.zip` export (`related_work.tex` + `comparison_table.tex` + `references.bib`).
5. **View 4 — Benchmark & Ablation Telemetry Panel:**
   * Comparative charts pulling sprint records (`full_mas` vs. `single_agent` vs. `unconstrained_json` vs. `no_ltm_no_lightrag`) for token cost, latency p50/p95, schema retry rate, and citation grounding rate.

### 9.3 Frontend Module Structure

```text
frontend/
├── src/
│   ├── app/                  # Router (TanStack Router / React Router), QueryClient, AuthProvider
│   ├── components/
│   │   ├── ui/               # shadcn/ui primitives (Button, Sheet, Tabs, Command, Table, Badge, Dialog)
│   │   ├── layout/           # AppShell, TopicSidebar, SprintTelemetryBar
│   │   ├── graph/            # KnowledgeGraphCanvas, LayerFilterToolbar, ProvenanceDrawer
│   │   ├── matrix/           # PaperMatrixTable, GapHeatmapChart, RejectPaperDialog
│   │   ├── synthesis/        # LatexEditorPane, CitationGroundingPopover, ExportBundleButton
│   │   └── benchmarks/       # AblationComparisonCharts, SprintEventTimeline
│   ├── hooks/                # useSprintWebSocket, useAuth, useTopicGraph
│   ├── lib/                  # apiClient (fetch/axios with cookie refresh), cn(), latexFormatter
│   └── types/                # OpenAPI-generated TypeScript DTOs
```

---

## 10. Observability, Evaluation & Ablation Benchmarking

### 10.1 Distributed OpenTelemetry & Langfuse Instrumentation

* **FastAPI:** `FastAPIInstrumentor.instrument_app(app)` creates root HTTP spans and injects W3C `traceparent` into RabbitMQ messages.
* **ADK Worker:** Extracts `traceparent` from `aio-pika` message headers, activates parent OTel context, and runs `GoogleADKInstrumentor().instrument()` so every ADK agent node, Gemini API call, and `McpToolset` JSON-RPC request attaches underneath the exact same Langfuse trace.
* **Custom Business Attributes:** Every sprint trace tags `langfuse.user.id`, `langfuse.session.id`, `litgraph.topic_id`, `litgraph.ablation_mode`, `litgraph.memory_cache_hits`, `litgraph.schema_retries`, and `litgraph.grounding_pass_rate`.

### 10.2 Automated Ablation Harness (`eval/run_benchmarks.py`)

Evaluates a curated 30-paper thesis gold dataset across four automated configurations controlled via `ablation_mode`:

| Ablation Mode | Configuration Delta | Primary Hypothesis Tested |
| :--- | :--- | :--- |
| `full_mas` | 4 ADK agents + Constrained Decoding + Hybrid Memory + LightRAG/Neo4j | Full production baseline. |
| `single_agent` | 1 monolithic `LlmAgent` wired to all MCP tools | Measures accuracy/grounding gain vs. token overhead of agent specialization. |
| `unconstrained_json` | Removes ADK `output_schema` (prompt-only JSON parsing) | Quantifies schema pass@1 and Neo4j/PostgreSQL insertion failure rates. |
| `no_ltm_no_lightrag` | Disables `PGVectorMemoryService`, blocklist, and LightRAG graph retrieval (naive vector chunks only) | Quantifies Sprint 2 duplicate suppression, latency savings, and multi-hop contradiction recall. |

---

## 11. Containerization & Deployment (`Dockerfile`s & `docker-compose.yml`)

### 11.1 Network Segmentation

* `edge_net`: Exposes Nginx frontend (`:80/:443`) and routes `/api/*` and `/ws/*` to FastAPI.
* `app_net`: Internal bridge connecting FastAPI, ADK Workers, RabbitMQ, and the three FastMCP servers.
* `data_net`: Isolated backend bridge (`internal: true`) for PostgreSQL 18, Neo4j 5, and migrations.
* `admin_net`: Carries only Neo4j. Docker does not publish ports for a container attached solely to internal networks, so Neo4j needs one non-internal network for its loopback-bound Browser/Bolt ports to reach the host.

### 11.2 Multi-Stage Backend / Worker / MCP `Dockerfile` (`docker/Dockerfile.backend`)

```dockerfile
# syntax=docker/dockerfile:1.7
FROM python:3.12-slim AS builder

COPY --from=ghcr.io/astral-sh/uv:0.5 /uv /usr/local/bin/uv
WORKDIR /app

ENV UV_COMPILE_BYTECODE=1 \
    UV_LINK_MODE=copy

COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev --no-install-project

COPY backend/ ./backend/
COPY mcp_servers/ ./mcp_servers/
COPY alembic/ ./alembic/
COPY alembic.ini ./
RUN uv sync --frozen --no-dev

FROM python:3.12-slim AS runtime
RUN groupadd -r litgraph && useradd -r -g litgraph litgraph \
    && apt-get update && apt-get install -y --no-install-recommends curl libpq5 \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY --from=builder --chown=litgraph:litgraph /app /app

ENV PATH="/app/.venv/bin:$PATH" \
    PYTHONUNBUFFERED=1

USER litgraph
EXPOSE 8000
CMD ["uvicorn", "backend.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 11.3 Multi-Stage Frontend `Dockerfile` (`docker/Dockerfile.frontend`)

```dockerfile
# syntax=docker/dockerfile:1.7
FROM node:22-alpine AS builder
WORKDIR /app
RUN corepack enable

COPY frontend/package.json frontend/pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile

COPY frontend/ ./
ARG VITE_AUTH_MODE=dev
ENV VITE_AUTH_MODE=${VITE_AUTH_MODE}
RUN pnpm build

FROM nginx:1.27-alpine AS runtime
COPY docker/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=builder /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### 11.4 Nginx Reverse Proxy (`docker/nginx.conf`)

```nginx
server {
    listen 80;
    server_name _;

    root /usr/share/nginx/html;
    index index.html;

    location /api/ {
        proxy_pass http://api:8000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_buffering off;
        gzip off;
    }

    location /ws/ {
        proxy_pass http://api:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_read_timeout 3600s;
        proxy_buffering off;
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

### 11.5 PostgreSQL 18 Initialization Script (`docker/init-pg.sql`)

```sql
CREATE EXTENSION IF NOT EXISTS vector;
CREATE EXTENSION IF NOT EXISTS citext;

CREATE SCHEMA IF NOT EXISTS litgraph;
CREATE SCHEMA IF NOT EXISTS adk;
CREATE SCHEMA IF NOT EXISTS lightrag;

-- The default search_path ("$user", public) would resolve to the litgraph
-- schema for the litgraph role. Unqualified third-party tables must never
-- land there (see 5.1).
DO $$
BEGIN
    EXECUTE format('ALTER DATABASE %I SET search_path = public', current_database());
END
$$;
```

### 11.6 Production-Ready `docker-compose.yml`

```yaml
services:
  postgres:
    image: pgvector/pgvector:pg18
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${POSTGRES_USER:-litgraph}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-litgraph_dev_pw}
      POSTGRES_DB: ${POSTGRES_DB:-litgraph}
    volumes:
      - pg18_data:/var/lib/postgresql
      - ./docker/init-pg.sql:/docker-entrypoint-initdb.d/01-init.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-litgraph} -d ${POSTGRES_DB:-litgraph}"]
      interval: 5s
      timeout: 5s
      retries: 10
    networks: [data_net]

  neo4j:
    image: neo4j:5.26-community
    restart: unless-stopped
    environment:
      NEO4J_AUTH: ${NEO4J_USER:-neo4j}/${NEO4J_PASSWORD:-neo4j_dev_pw}
      NEO4J_PLUGINS: '["apoc"]'
      NEO4J_server_memory_heap_initial__size: 512m
      NEO4J_server_memory_heap_max__size: 1G
      NEO4J_server_memory_pagecache_size: 512m
    ports:
      - "127.0.0.1:7474:7474"
      - "127.0.0.1:7687:7687"
    volumes:
      - neo4j_data:/data
    healthcheck:
      test: ["CMD-SHELL", "cypher-shell -u ${NEO4J_USER:-neo4j} -p ${NEO4J_PASSWORD:-neo4j_dev_pw} 'RETURN 1'"]
      interval: 10s
      timeout: 5s
      retries: 12
    networks: [data_net, admin_net]

  rabbitmq:
    image: rabbitmq:4.0-management-alpine
    restart: unless-stopped
    environment:
      RABBITMQ_DEFAULT_USER: ${RABBITMQ_USER:-litgraph}
      RABBITMQ_DEFAULT_PASS: ${RABBITMQ_PASS:-rabbitmq_dev_pw}
    ports:
      - "127.0.0.1:15672:15672"
    volumes:
      - rabbitmq_data:/var/lib/rabbitmq
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "-q", "ping"]
      interval: 10s
      timeout: 5s
      retries: 10
    networks: [app_net]

  alembic-migrate:
    build:
      context: .
      dockerfile: docker/Dockerfile.backend
    command: ["alembic", "upgrade", "head"]
    env_file: [.env]
    depends_on:
      postgres:
        condition: service_healthy
    networks: [data_net]

  academic-search-mcp:
    build:
      context: .
      dockerfile: docker/Dockerfile.backend
    command: ["python", "-m", "mcp_servers.academic_search.server"]
    env_file: [.env]
    volumes:
      - pdf_artifacts:/data/pdfs:rw
    networks: [app_net]

  corpus-rag-mcp:
    build:
      context: .
      dockerfile: docker/Dockerfile.backend
    command: ["python", "-m", "mcp_servers.corpus_rag.server"]
    env_file: [.env]
    environment:
      LIGHTRAG_KV_STORAGE: PGKVStorage
      LIGHTRAG_VECTOR_STORAGE: PGVectorStorage
      LIGHTRAG_DOC_STATUS_STORAGE: PGDocStatusStorage
      LIGHTRAG_GRAPH_STORAGE: Neo4JStorage
    volumes:
      - pdf_artifacts:/data/pdfs:ro
    depends_on:
      postgres:
        condition: service_healthy
      neo4j:
        condition: service_healthy
    networks: [app_net, data_net]

  litgraph-kg-mcp:
    build:
      context: .
      dockerfile: docker/Dockerfile.backend
    command: ["python", "-m", "mcp_servers.litgraph_kg.server"]
    env_file: [.env]
    depends_on:
      postgres:
        condition: service_healthy
      neo4j:
        condition: service_healthy
      alembic-migrate:
        condition: service_completed_successfully
    networks: [app_net, data_net]

  api:
    build:
      context: .
      dockerfile: docker/Dockerfile.backend
    command: ["uvicorn", "backend.main:app", "--host", "0.0.0.0", "--port", "8000"]
    env_file: [.env]
    volumes:
      - pdf_artifacts:/data/pdfs:rw
    depends_on:
      postgres:
        condition: service_healthy
      neo4j:
        condition: service_healthy
      rabbitmq:
        condition: service_healthy
      alembic-migrate:
        condition: service_completed_successfully
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks: [edge_net, app_net, data_net]

  adk-worker:
    build:
      context: .
      dockerfile: docker/Dockerfile.backend
    command: ["python", "-m", "backend.workers.sprint_consumer"]
    env_file: [.env]
    deploy:
      replicas: 2
    depends_on:
      rabbitmq:
        condition: service_healthy
      academic-search-mcp:
        condition: service_started
      corpus-rag-mcp:
        condition: service_started
      litgraph-kg-mcp:
        condition: service_started
    networks: [app_net, data_net]

  ingest-worker:
    build:
      context: .
      dockerfile: docker/Dockerfile.backend
    command: ["python", "-m", "backend.workers.ingest_consumer"]
    env_file: [.env]
    depends_on:
      rabbitmq:
        condition: service_healthy
      corpus-rag-mcp:
        condition: service_started
    networks: [app_net, data_net]

  frontend:
    build:
      context: .
      dockerfile: docker/Dockerfile.frontend
      args:
        VITE_AUTH_MODE: ${AUTH_MODE:-dev}
    ports:
      - "8080:80"
    depends_on:
      api:
        condition: service_healthy
    networks: [edge_net]

volumes:
  pg18_data:
  neo4j_data:
  rabbitmq_data:
  pdf_artifacts:

networks:
  edge_net:
  app_net:
  admin_net:
  data_net:
    internal: true
```

---

## 12. Monorepo Structure & Group Implementation Plan

### 12.1 Recommended Repository Layout

```text
litgraph/
├── alembic/                  # PostgreSQL 18 migrations (litgraph schema only)
├── backend/
│   ├── agents/               # Google ADK 2.0 Workflow, LlmAgents, GroundingRouter, Callbacks
│   ├── api/v1/               # FastAPI routers (auth, topics, sprints, papers, graph, synthesis, ws)
│   ├── auth/                 # Dual-mode AuthStrategy (DevPasswordStrategy, GoogleOAuthStrategy)
│   ├── core/                 # Settings (Pydantic), OTel + Langfuse setup, RabbitMQ client
│   ├── db/                   # Async SQLAlchemy 2.0 models (UUID v7), PGVectorMemoryService, Neo4j driver
│   └── workers/              # RabbitMQ sprint & ingestion consumers
├── mcp_servers/
│   ├── academic_search/      # FastMCP server #1 (OpenAlex, arXiv, SSRF-safe PDF fetch)
│   ├── corpus_rag/           # FastMCP server #2 (PyMuPDF4LLM, LightRAG PG+Neo4j, MCP Resources)
│   └── litgraph_kg/          # FastMCP server #3 (Neo4j taxonomy Cypher + PG18 matrix & blocklist)
├── frontend/                 # Vite + React + Tailwind CSS v4 + shadcn/ui studio
├── eval/                     # 30-paper gold dataset, ablation runner, Langfuse metric exporter
├── docker/                   # Dockerfile.backend, Dockerfile.frontend, nginx.conf, init-pg.sql
├── docker-compose.yml
└── pyproject.toml
```

### 12.2 Parallel Team Workstreams (4-Week Execution Split)

| Milestone | Backend & Infra Lead | ADK & MCP Lead | Knowledge Graph & Eval Lead | Frontend Studio Lead |
| :--- | :--- | :--- | :--- | :--- |
| **Week 1** | Docker Compose, PG18 + Alembic UUID v7 schema, dual-mode Auth (`dev` + Google OAuth), RabbitMQ setup. | `academic-search-mcp` + `litgraph-kg-mcp` FastMCP scaffolding & Pydantic schemas. | Neo4j constraints + LightRAG (`PG*Storage` + `Neo4JStorage`) inside `corpus-rag-mcp`. | Vite + Tailwind + shadcn/ui shell, editorial theme, Auth flows, Topic CRUD. |
| **Week 2** | FastAPI REST endpoints + WebSocket RabbitMQ event relay + W3C `traceparent` injection. | ADK 2.0 Workflow Graph (`search_strategist` -> parallel `paper_extractor` -> `gap_taxonomy_analyst` -> `synthesis_reviewer`). | Canonical + LightRAG graph bridge queries, gap heatmap Cypher, contradiction detector. | Interactive Neo4j Knowledge Graph canvas + Provenance evidence drawer. |
| **Week 3** | Langfuse OTel dashboard, security hardening (PDF sanitization, RO MCP scopes, DLX retries). | Deterministic `GroundingRouter`, `PGVectorMemoryService`, sliding-window compaction callbacks. | Build 30-paper thesis gold dataset & automated ablation suite (`full_mas` vs. 3 ablations). | Paper Matrix table, Gap Heatmap, LaTeX Synthesis Studio with clickable citations. |
| **Week 4** | Production `AUTH_MODE=prod` Google OAuth validation & load/failure testing. | Latency/token tuning, edge-case schema recovery. | Execute final ablations, export Langfuse traces & statistical comparison tables. | Ablation Telemetry dashboard + final UI polish & demo script. |
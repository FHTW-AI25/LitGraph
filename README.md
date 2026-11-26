# LitGraph

**Autonomous literature synthesis and research-gap mapper.**

LitGraph helps with the *Related Work* and *Problem Statement* chapters of a thesis. Given a research topic, a team of AI agents finds open-access papers, extracts a structured comparison matrix from them, builds a knowledge graph, points out what has not been studied yet, and drafts LaTeX in which every citation is checked against the papers actually ingested.

> **Status: design phase.** This repository currently contains the approved technical design ([docs/TDD.md](docs/TDD.md)) and no implementation yet. Everything below describes the planned system. Commands and paths are taken from the design and have not been run.

## Why

Reading dozens of papers by hand and reconciling their datasets and metrics does not scale. A single-prompt RAG pipeline is faster but invents citations, forgets research preferences between sessions, and misses contradictions that span several papers. LitGraph addresses these with:

- **Specialised agents** with narrow tool permissions instead of one agent that can do everything.
- **Schema-constrained extraction**, so each paper becomes a validated row rather than free text.
- **Two complementary graphs**: a semantic one for open-ended discovery and a deterministic one for exact gap queries.
- **A deterministic citation check**: a draft is only accepted when every `\cite{key}` resolves to an ingested paper.

## What a research sprint does

A user starts a *sprint* for a topic with a focus prompt, a year range, and a paper limit. The sprint runs in the background and streams progress to the browser.

```mermaid
flowchart LR
    S["Search Strategist<br/>finds candidate papers"] --> G["Candidate Gate<br/>downloads PDFs"]
    G --> E["Paper Extractors<br/>(up to 10 in parallel)"]
    E --> A["Gap & Taxonomy Analyst<br/>coverage matrix, contradictions"]
    A --> R["Synthesis Reviewer<br/>drafts LaTeX + BibTeX"]
    R --> C{"Grounding Router<br/>all citations verified?"}
    C -- "no, up to 3 retries" --> R
    C -- "yes" --> D["Save results and memory"]
```

| Step | Kind | What it produces |
| :--- | :--- | :--- |
| Search Strategist | LLM agent | A search plan with candidate DOIs / arXiv IDs, skipping papers already ingested or rejected |
| Candidate Gate | Python | Downloaded PDFs from allowlisted open-access hosts |
| Paper Extractor | LLM agent, parallel | One `PaperMatrixRow` per paper (task, modality, architecture, datasets, metrics, limitations, verbatim evidence quote) and typed relations between papers |
| Gap & Taxonomy Analyst | LLM agent, read-only | A gap report from coverage cross-tabulations and contradiction queries |
| Synthesis Reviewer | LLM agent, read-only | `related_work.tex`, `comparison_table.tex`, `references.bib` |
| Grounding Router | Python | Accept or send back for revision |

## The web studio

- **Knowledge graph explorer**: papers and their `EXTENDS`, `OUTPERFORMS`, and `CONTRADICTS` relations, with an optional overlay of automatically extracted concepts. Selecting a node or edge shows the supporting quote and lets you reject a paper permanently.
- **Comparison matrix and gap heatmap**: a sortable table of extracted rows, and an architecture-versus-dataset heatmap where empty cells are candidate thesis gaps.
- **LaTeX synthesis studio**: the generated text beside a rendered preview, with each citation linked to its evidence, and export as a `.zip`.
- **Benchmark panel**: token cost, latency, schema retry rate, and citation grounding rate across ablation modes.

## Architecture

```mermaid
flowchart TB
    UI["React SPA"] <--> API["FastAPI<br/>REST + WebSocket"]
    API -- "sprint jobs" --> MQ["RabbitMQ"]
    MQ --> W["ADK worker pool<br/>(agent workflow)"]
    W -- "progress events" --> MQ
    MQ -- "live updates" --> API
    W --> M1["academic-search-mcp"]
    W --> M2["corpus-rag-mcp"]
    W --> M3["litgraph-kg-mcp"]
    M2 & M3 --> PG[("PostgreSQL 18<br/>+ pgvector")]
    M2 & M3 --> NEO[("Neo4j 5")]
    API --> PG
    API --> NEO
```

- The API never runs agents itself. Starting a sprint publishes a job to RabbitMQ and returns immediately; workers publish progress events that the API relays over a WebSocket.
- Agents reach data and the outside world only through three MCP servers, each with read-only and read-write tokens:

  | Server | Responsibility |
  | :--- | :--- |
  | `academic-search-mcp` | OpenAlex and arXiv search, citation snowballing, PDF download from an allowlist of scholarly hosts |
  | `corpus-rag-mcp` | PDF to Markdown, LightRAG indexing and retrieval, per-section paper resources |
  | `litgraph-kg-mcp` | The curated paper graph, the comparison matrix, the rejected-paper blocklist, coverage and contradiction queries |

- Neo4j holds two separate graphs: a **canonical taxonomy graph** of papers, datasets, metrics, and methods written from validated rows, and a **LightRAG semantic graph** of automatically extracted entities, isolated per topic.
- PostgreSQL holds application data, agent sessions, long-term agent memory (vector search), and LightRAG's key-value and vector stores, in three separate schemas.
- One distributed trace covers the HTTP request, the queue hop, every agent step, and every tool call, exported through OpenTelemetry to Langfuse.

## Tech stack

| Layer | Technology |
| :--- | :--- |
| Agents | Google ADK 2.0 with Gemini models |
| Tools | FastMCP (Streamable HTTP) |
| API | FastAPI, Python 3.12, Pydantic v2 |
| Data | PostgreSQL 18 + pgvector, SQLAlchemy 2.0 (async), Alembic |
| Graph and retrieval | Neo4j 5, LightRAG, PyMuPDF4LLM |
| Messaging | RabbitMQ 4 with aio-pika |
| Auth | Local password login in development; Google OAuth 2.0 (OIDC + PKCE) in production; JWT in HttpOnly cookies |
| Frontend | Vite, React 19, TypeScript, Tailwind CSS v4, shadcn/ui, Cytoscape.js, TanStack Query and Table, CodeMirror 6, KaTeX |
| Observability | OpenTelemetry, Langfuse |
| Packaging | Docker Compose, `uv` (Python), `pnpm` (Node 22), Nginx |

## Planned repository layout

```text
alembic/            PostgreSQL migrations (litgraph schema only)
backend/
  agents/           ADK workflow, agents, grounding router, callbacks
  api/v1/           FastAPI routers
  auth/             Dev and Google OAuth strategies
  core/             Settings, tracing, RabbitMQ client
  db/               SQLAlchemy models, vector memory service, Neo4j driver
  workers/          Sprint and PDF-ingestion consumers
mcp_servers/        academic_search/, corpus_rag/, litgraph_kg/
frontend/           React studio
eval/               Gold dataset and ablation runner
docker/             Dockerfiles, nginx.conf, init-pg.sql
docker-compose.yml
pyproject.toml
```

## Running it (planned)

Once implemented, the whole stack is designed to start with Docker Compose from a `.env` file:

```bash
docker compose up --build
```

| URL | Service |
| :--- | :--- |
| `http://localhost:8080` | Web studio (Nginx, proxies `/api` and `/ws` to the API) |
| `http://127.0.0.1:7474` | Neo4j Browser |
| `http://127.0.0.1:15672` | RabbitMQ management UI |

Database migrations run automatically through the `alembic-migrate` service before the API starts. With `AUTH_MODE=dev` a demo user is seeded for local login; the API refuses to start if `AUTH_MODE=dev` is combined with `APP_ENV=production`. Required environment variables, including LLM and Langfuse credentials, will be documented in a `.env.example` when the scaffolding lands.

## Evaluation

The design includes an ablation harness (`eval/run_benchmarks.py`) that runs a 30-paper gold dataset through four configurations:

| Mode | What changes | What it measures |
| :--- | :--- | :--- |
| `full_mas` | Nothing; the full system | Baseline |
| `single_agent` | One agent with all tools | Benefit of specialisation against its token cost |
| `unconstrained_json` | No output schema, prompt-only JSON | Schema pass rate and insertion failures |
| `no_ltm_no_lightrag` | No long-term memory, blocklist, or graph retrieval | Duplicate suppression and multi-hop contradiction recall |

## Security

- Text from PDFs is treated as untrusted data: it is sanitised and wrapped in explicit boundaries before an agent sees it.
- PDF downloads are limited to an allowlist of scholarly hosts, with private-address checks on every redirect, a content-type check, and a 25 MB cap.
- Only the extractor agent can write; the other agents use read-only tokens that the servers enforce.
- Agents and users never supply raw Cypher or SQL; all queries are parameterised templates.

## Non-goals

- Bypassing paywalls or fetching PDFs from hosts outside the allowlist.
- Replacing a collaborative LaTeX editor. LitGraph exports verified `.tex` and `.bib` files with a preview.

## Versioning

LitGraph uses [Semantic Versioning](https://semver.org/). The current version is in the [VERSION](VERSION) file, changes are recorded in [CHANGELOG.md](CHANGELOG.md), and the policy and release steps are in [docs/VERSIONING.md](docs/VERSIONING.md).

## Documentation

- [docs/TDD.md](docs/TDD.md): the full technical design, including schemas, API contracts, queue topology, Dockerfiles, and the four-week implementation plan. It is the source of truth while the code is being written.
- [docs/IMPLEMENTATION_PLAN.md](docs/IMPLEMENTATION_PLAN.md): milestones, tasks, dependencies, and the check that proves each milestone is done.
- [docs/DECISIONS.md](docs/DECISIONS.md): design decisions made after the TDD was approved, with their reasoning.
- [CLAUDE.md](CLAUDE.md): guidance for AI coding assistants working in this repository.

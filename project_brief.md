# NaviLex — Implementation Plan (Dockerized, SQLite-only)

### Assumptions

- Data sources: open portals (`pravo.gov.ru`, `publication.pravo.gov.ru`, `docs.cntd.ru`) with custom parsers.
- Scope: federal first; add 1–2 pilot regions in phase 2.
- Infra: VDS with Docker; deploy to `/data/projects/ru-law-mcp/` using containers. MacOS for development.
- Delivery: primary channel is Web‑agent (SaaS UI) backed by MCP server; MCP/SDK/API are secondary for integrations.
- Storage: **SQLite only** for metadata; FAISS for embeddings. No Postgres in phase 1.

### Architecture

- **Web‑agent** (SaaS UI): search, answers with citations, reports, history/folders, watchlists, team sharing; consumes MCP tools via internal API.
- **MCP server** (Python `mcp` SDK) tools: `search_norms`, `get_norm`, `trace_references`, `compare_federal_regional`, `explain_answer`.
- **Storage**: SQLite DB (`/app/db/law.db`) + FAISS indices (`/app/indices`).
- **Ingestion**: Parsers produce hierarchical nodes, citations, version windows; runs as one-shot container job.
- **Graph + RAG**: Citation graph over norms; RAG with date-aware retrieval and citation-only synthesis.
- **Permalinks**: Stable `node_id` permalink service returning both our permalink and authoritative external URLs; snapshots for unstable sources.
- **Web API**: thin BFF layer (within web service) to call MCP, format reports, manage users/sessions.

### Linking & Permalinks

- Inputs accepted: authoritative URL, canonical citation string, or internal `node_id`.
- Normalize to `SourceRef { node_id, law_number, jurisdiction, edition_date?, article?, point?, subpoint?, anchor, external_url?, version_from?, version_to? }`.
- Outputs include both `external_url` (deep link when possible) and `permalink` `/v1/perm/n/{node_id}`.
- Permalink supports `?as_of=YYYY-MM-DD`; redirects to authoritative URL when stable, else renders snapshot.

### Containers & Runtime

- Services: `web` (UI+BFF), `app` (MCP), `perm` (permalink), plus one‑shot `ingest`.
- Single app image (multi-stage, non-root). Modes via entrypoint: `serve` (MCP), `ingest`, `perm` (permalink HTTP).
- Volumes (bind mounts on VDS):
  - `/app/data` → `/data/projects/ru-law-mcp/volumes/data`
  - `/app/indices` → `/data/projects/ru-law-mcp/volumes/indices`
  - `/app/cache` → `/data/projects/ru-law-mcp/volumes/cache`
  - `/app/db` → `/data/projects/ru-law-mcp/volumes/db`
  - `/app/snapshots` → `/data/projects/ru-law-mcp/volumes/snapshots`
- Web service stores no large data; user/session/config via env/IdP; optional `web/uploads` if needed.
- Healthchecks: CLI self-check for DB + FAISS presence.

### Key Files/Directories

- `server/`
  - `mcp_server.py`, `config.py`, `models.py`, `store.py` (SQLite schema/CRUD), `faiss_index.py`, `graph.py`.
  - `resolver.py` (URL/citation parsing → `SourceRef`), `permalink.py` (HTTP service).
  - `ingest/` → `fetch_open_sources.py`, `parse_pravo.py`, `parse_cntd.py`, `normalize.py`, `embed_chunks.py`.
  - `rag.py`, `tools/` (`search_norms.py`, `get_norm.py`, `trace_references.py`, `compare_federal_regional.py`, `explain_answer.py`).
- `docker/` → `Dockerfile`, `entrypoint.sh`, `.dockerignore`.
- Root → `docker-compose.yml` (services: `app`, `perm`), `compose.env.example`, `scripts/bootstrap.sh`, `scripts/deploy_vds.sh`, `requirements.txt`, `README.md`.
- `web/` → UI source (e.g., Next.js/React or minimal FastAPI+Templates) with routes: `/search`, `/report`, `/watchlists`.

### Data Model

- `laws(id, title, jurisdiction, number, adopted_at, effective_from, effective_to, status)`
- `nodes(id, law_id, level, ordinal, title, text, anchor, effective_from, effective_to)`
- `citations(src_node_id, dst_law_hint, dst_anchor_hint, type)`
- `edges(src_node_id, dst_node_id, type)`
- `embeddings(node_id, vector_ref)` where `vector_ref` maps to FAISS index row
- `snapshots(id, node_id, as_of, source_url, hash, format, path)`

### Services & Components Diagram

```mermaid
graph TD
  subgraph app_container [Container app]
    APP[MCP Server - service app] --> T[Tools API]
    APP --> RAG[RAG Engine]
    APP --> G[Graph API]
    APP --> RES[Resolver]
    RAG --> RET[(FAISS Index\n/app/indices)]
    G --> DB[(SQLite DB\n/app/db/law.db)]
  end

  subgraph perm_container [Container perm]
    PERM[Permalink Service] --> SNAP[(Snapshots\n/app/snapshots)]
  end

  subgraph web_container [Container web]
    WEB[Web‑agent UI+BFF] -->|calls| APP
    WEB -->|links| PERM
  end

  U[End User / IDE Client] -->|MCP protocol| APP
  U2[End User / Browser] -->|HTTPS| WEB
  RES -. normalize .-> PERM
  T -->|returns permalinks| PERM

  INJ[Ingestion Job\napp ingest] --> SRC[Open Sources\npravo.gov.ru, cntd]
  INJ --> DB
  INJ --> RET

  classDef vol fill:#eef,stroke:#99a;
  class DB,RET,SNAP vol;
```

### Process Flowcharts

#### Ingestion Flow

```mermaid
flowchart TD
  A[Start Ingestion] --> B[Fetch raw docs\npravo.gov.ru & cntd]
  B --> C[Parse structure\nlaw->article->point->subpoint]
  C --> D[Extract citations\ninternal/external refs]
  D --> E[Normalize IDs & anchors]
  E --> F[Persist to SQLite]
  F --> G[Chunk nodes for embeddings]
  G --> H[Compute embeddings\nbuild FAISS index]
  H --> I[Resolve citations -> edges]
  I --> J[Snapshot key nodes]
  J --> K[Done]
```



#### Query -> Retrieval -> Answer Flow

```mermaid
flowchart TD
  Q[User Query] --> QR[Query rewrite]
  QR --> R1[Semantic retrieval\nFAISS top-k]
  R1 --> R2[Structural expansion\nparents/children/linked]
  R2 --> F1[Filter by date\nas_of or now]
  F1 --> RK[Re-rank by score\n+ authority]
  RK --> S[Synthesis\ncitation-only]
  S --> O1[Answer + citations]
  O1 --> O2[Include external_url + permalink]
```



#### Permalink Resolution Flow

```mermaid
flowchart TD
  U[Input: URL / citation / node_id] --> N[Normalize to SourceRef]
  N --> L{Have authoritative deep link?}
  L -- Yes --> X[Return external_url + permalink]
  L -- No --> Y[Render snapshot page]
  Y --> X
```



#### Citation Resolution Flow

```mermaid
flowchart TD
  R[Resolve Citations] --> P[Match dst_law_hint -> law]
  P --> A1[Locate anchor in nodes]
  A1 --> M{Unique match?}
  M -- Yes --> E1[Create edge src_to_dst type]
  M -- Multiple --> D1[Disambiguate by context/date]
  D1 --> E1
  M -- None --> E2[Mark unresolved for manual rules]
```

### Top Risks & Mitigations

- **Data ingestion quality**: unstable HTML/XML, layout drift, rate limits.
  - Mitigation: adapter-based parsers, caching/snapshots, retries, monitoring.
- **Citation resolution**: ambiguous cross-law refs and anchors.
  - Mitigation: heuristics + rules, context-aware disambiguation, manual override table, eval set.
- **Versioning/temporality**: correct “as-of” selection across edits/utraty sily.
  - Mitigation: normalized effective windows, precedence rules, date-aware retrieval/ranking.

### Risk-Testing Stages (New)

- Stage RT1 — Ingestion Chaos Tests (top risk: data ingestion)
  - Goal: validate parsers against layout drift and partial failures.
  - Method: replay cached pages with mutations (missing tags, reordered blocks, bad encodings), throttle network; measure parse success rate and coverage.
  - Exit: ≥98% parse success over 1k mutated samples; retries recover ≥90% of transient errors.

- Stage RT2 — Citation Disambiguation Bench (top risk: citation resolution)
  - Goal: evaluate anchor/link resolution accuracy across internal/external refs.
  - Method: labeled set of 500 refs; test heuristics + rules; ablate context windows; report precision/recall@1 and unresolved rate.
  - Exit: ≥0.9 precision@1, ≥0.9 recall on internal refs; unresolved <5% overall.

- Stage RT3 — Temporal Consistency Suite (top risk: versioning/temporality)
  - Goal: ensure correct as-of selection and loss-of-force handling.
  - Method: queries with explicit dates spanning amendments; verify chosen nodes match effective windows; simulate overlapping edits.
  - Exit: 100% correctness on dated gold set (≥200 cases); no overlap violations in DB constraints.

- Stage RT4 — Retrieval Recall Smoke (supporting risk: retrieval fidelity)
  - Goal: ensure dense retrieval recalls the right norms before synthesis.
  - Method: 200 gold Q→article pairs; measure recall@k vs FAISS params; tune HNSW/IVF.
  - Exit: recall@10 ≥ 0.95 on gold; latency p95 < 150ms on VDS.

- Stage RT5 — Hallucination Guard (supporting risk: synthesis)
  - Goal: enforce citation-only answers.
  - Method: adversarial prompts; block uncited claims; ensure refusal when evidence absent.
  - Exit: 0 uncited claims in 200 adversarial cases; proper refusal path engaged.

### End-to-End (containerized)

1) `docker compose run --rm app ingest` → fetch/parse/normalize → SQLite → embeddings (FAISS) → edges → snapshots.

2) `docker compose up -d app perm web` → start MCP server, permalink service и веб‑агент.

3) Web‑agent вызывает MCP инструменты, формирует ответы с `external_url` + `permalink` и отчёты; MCP инструменты остаются доступными напрямую при интеграции.

### Security & Ops

- Non-root container; read-only app layer; writable volumes only.
- Environment via `compose.env`; no secrets in images.
- Image pruning safe: data lives in volumes; source not required on host.

### Deployment (Docker, SQLite)

- Directory: `/data/projects/ru-law-mcp/` with `docker-compose.yml`, `compose.env`, `volumes/`.
- Build: `docker compose build --no-cache`
- Ingest: `docker compose run --rm app ingest`
- Serve: `docker compose up -d app perm web`
- Logs: `docker compose logs -f app perm web`

### Milestones

1) Skeleton + Dockerfile + compose + resolver + permalink skeleton (SQLite wired).

2) Ingestion + FAISS; MCP `search_norms` returns urls + permalinks. Web‑agent bare search UI hitting MCP. → includes RT1, RT4 smoke.

3) Graph resolution + traversal + date versioning; permalink time-travel. → includes RT2, RT3.

4) Full RAG with citation-only synthesis; MCP `explain_answer` includes links. Web‑agent: answers with citations, report export, history. → includes RT5.

5) Pilot regions; `compare_federal_regional` with dual links. Web‑agent: comparison view, watchlists/alerts pilot. → rerun RT1–RT3 on regional set.

### Target Users and Delivery Format

- Most numerous users: in-house юристы и комплаенс (SMB/enterprise) + внешние консультанты.
- Primary delivery: web‑agent (SaaS). MCP/SDK — дополнительный канал для интеграторов и IDE/агентов.
- Web‑agent must provide:
  - Semantic search + link traversal with versioning.
  - Concise answers with exact citations, external links and permalinks.
  - Report export (PDF/Docx/Markdown) with sources.
  - Query history, folders, team sharing and access controls.
  - Watchlists/alerts for changes in tracked topics.
  - Federal vs regional comparison per topic.
  - As_of date, jurisdictions and traversal depth settings.

### MVP Priorities

- Web search → answer with citations → report → permalinks.
- Watchlist of changes for saved queries.
- Account area: history, tags, exports.



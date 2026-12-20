<h1 align="center">Sairam Ugge</h1>
<h2 align="center">GenAI &amp; Backend Engineer @Ascendion · Multi-Agent LLM Orchestration · RAG · Event-Driven Backends</h2>
<p align="center">Python · Go · FastAPI · gRPC &nbsp;|&nbsp; Open-Source AI Infrastructure &nbsp;|&nbsp; 📍 Hyderabad, India</p>

<p align="center"><em>One AI-native developer-tooling stack, end to end — code intelligence (trelix, Graph-Forge), execution (ag-bash), orchestration (MindForge, ContextOS, Agent-Forge), and production safety (Tombstone, RateCap) — plus the LLM infrastructure underneath it (kelvran) and the MCP servers that connect it to agents (mcpsmiths).</em></p>

<!-- <p align="center">
  <img src="https://komarev.com/ghpvc/?username=sairam0424&label=Profile%20views&color=0e75b6&style=flat" alt="Profile views" />
</p> -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sairam0424/sairam0424/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/sairam0424/sairam0424/output/github-contribution-grid-snake.svg" />
  <img alt="GitHub contribution snake" src="https://raw.githubusercontent.com/sairam0424/sairam0424/output/github-contribution-grid-snake.svg" />
</picture>

---

### 🚀 About Me

- 🧠 **GenAI & Backend Engineer @Ascendion** (Jun 2024 – Present) — I build multi-agent LLM systems and event-driven backends that ship to real production traffic.
- 🤖 **Co-built and production-hardened Pensieve**, an AI process-orchestration engine — multi-agent LLM workflows, human-in-the-loop approval gates, real-time streaming, and governed LLM routing across cloud providers. *(2K+ daily users across domains.)*
- 🧩 **AAVA Code (AI coding plugin for VS Code)** — *architected the backend* and re-architected a single-agent prototype into a multi-agent orchestration system (Main-Agent + sub-agent via crewAI flows; 150+ skills, 40+ tools, ~60 commands); also contributed to the VS Code frontend. *(3K+ daily users across 5+ client environments.)*
- 🔁 **Co-built a prompt-driven execution engine** (LLM agent orchestration with RAG + ReAct) — raised first-pass acceptance from 65% to 85% and cut planning from 1.5h to 15min. *(1.5K+ users.)*
- ⚙️ **Owned backend systems end-to-end** (API design, data modeling, event-driven pipelines) — a decoupled Redis Streams + SSE pub/sub replaced client polling, cutting latency to sub-150ms. *(10K+ events/day for 2.5K+ users.)*
- 🎨 Co-built a **GenAI wireframe generator** (PRDs/sketches/prompts → production-ready UI artifacts) and a **prompt-to-React system** (wireframes → modular components + routing); also **led a React → Angular re-architecture** with an SSE-driven real-time backend that cut UI load latency ~30%.
- 🛠️ Open-source builder — author of **[MindForge](https://github.com/sairam0424/MindForge), [trelix](https://github.com/sairam0424/trelix), [Tombstone](https://github.com/sairam0424/Tombstone), Graph-Forge *(private)*, Agent-Forge *(private)*, [ContextOS](https://github.com/sairam0424/ContextOS), [ag-bash](https://github.com/sairam0424/ag-bash) & more** — agent frameworks, code-intelligence engines, production-reliability tooling, and AI-native infrastructure spanning personal projects and the **[kelvran](https://github.com/kelvran)**/**[mcpsmiths](https://github.com/mcpsmiths)** orgs. *(See Featured Projects below.)*
- 🏆 Competitive programmer — **Google Code Jam '23** (AIR 420; 3,687 / 85,000+), **Meta Hacker Cup '22**, **Flipkart GRiD '22** top tier; mentored 250–300 students in DSA.
- 🌱 Currently going deeper on **multi-agent orchestration, RAG, and distributed-systems design**.
- 📫 Reach me at **uggesairam0000@gmail.com** · 📄 [Resume](http://bit.ly/4rTi7s0) · 💼 [LinkedIn](https://linkedin.com/in/sairam0424)

### 🔭 Now

- Pushing trelix, ag-bash, and MindForge through their next hardening + release cycle
- Growing kelvran's gateway/evals and mcpsmiths' MCP servers past solo-maintainer scale.

---

### 🧩 Featured Projects

Open-source AI infrastructure I build in the open — agent frameworks, code-intelligence engines, and developer tooling. Commit counts are a build-signal only; each card describes architecture and tech, not adoption.

**trelix, live** — real terminal output, not staged: `trelix query` doing semantic search over its own retrieval-pipeline source, correctly ranking `reciprocal_rank_fusion` first for a query about RRF fusion.

![trelix query demo — semantic search over its own retrieval pipeline, correctly ranking reciprocal_rank_fusion first](./assets/trelix-demo.gif)

#### 🧠 Code Intelligence & Engines

| Project | What it is & Tech |
|---------|-------------------|
| **[trelix](https://github.com/sairam0424/trelix)** · `1,881 commits` | Fast, reliable code intelligence — Tree-sitter AST parsing, contextual hybrid search, adaptive query planning, call-graph expansion & LLM synthesis across 20+ languages with zero infra. Ships as a PyPI CLI, a multi-arch Docker image (`ghcr.io/sairam0424/trelix`), MCP/LangChain/LlamaIndex retriever packages, plus a GitHub Action (`trelix-index-action`) for CI-based repo indexing.<br>`Python` · `Tree-sitter` · `BM25` · `CLI` |
| **[gRPC Microservices](https://github.com/sairam0424/gRPC-micro-services)** · `317 commits` — *Order Processing System* | Polyglot event-driven microservices — gRPC internal RPC + REST gateway, **etcd leader election**, **ACID inventory reservations**, a **Saga orchestrator**, metric-based read routing across PostgreSQL replicas, **Debezium/WAL CDC outbox**, Bloom filters, Redis caching, **DLQ + idempotency**, and observability via Envoy L7 (OpenTelemetry/Prometheus/Grafana).<br>`Go` · `Python` · `gRPC` · `PostgreSQL` · `Kafka` · `etcd` |
| **Graph-Forge** · `574 commits` *(private)* | AI-native distributed code-intelligence platform — code modeled as a Neo4j knowledge graph + Chroma semantic embeddings, served by ~19 polyglot microservices over gRPC/REST. Kafka ingestion, Tree-Sitter AST parsing, full OpenTelemetry/Jaeger/Prometheus/Grafana stack via Envoy. RAG over massive codebases.<br>`Go` · `Python` · `gRPC` · `Neo4j` · `Chroma` · `Kafka` · `Next.js` |
| **[ag-bash](https://github.com/sairam0424/ag-bash)** · `526 commits` | AI-native bash interpreter with fork-speculation (`bash.fork()`/`bash.speculate()` — parallel speculative execution with copy-on-write branches, a capability no peer sandboxed-shell project has) — exposed as the `@ag-bash/bash` shell engine plus an MCP server and an agent terminal bridge. Tree-sitter WASM parser, esbuild (ESM+CJS), WASM runtimes (CPython, QuickJS, SQLite3).<br>`TypeScript` · `WebAssembly` · `MCP` · `Tree-sitter` · `pnpm` |

<details>
<summary><strong>How trelix actually works</strong> (simplified from <a href="https://github.com/sairam0424/trelix#how-it-works">its own repo README</a> — the real pipeline has more optional legs than this)</summary>

```mermaid
flowchart LR
    A[Repository] --> B[Parser: 26 languages]
    B --> C[Chunker + Embedder]
    C --> D[(Vector + SQLite index)]

    Q[User Query] --> E[Adaptive Router]
    E --> F[Vector Search]
    E --> G[Contextual BM25]
    E --> H[Graph Expansion]
    D --> F
    D --> G
    D --> H
    F --> I[RRF Fusion + Rerank]
    G --> I
    H --> I
    I --> J[LLM Synthesis / GraphRAG]
```

</details>

#### 🛡️ Production Reliability & Delivery

| Project | What it is & Tech |
|---------|-------------------|
| **[Tombstone](https://github.com/sairam0424/Tombstone)** · `1,034 commits` | Production intelligence layer for feature flags at scale — blast-radius gating, circuit-breaker auto-rollback, Merkle-linked audit log, causal incident correlation ("What Changed?"), and Knight Capital–style tombstoning of stale flags. Polyglot monorepo.<br>`Go` · `Python` · `TypeScript` · `PostgreSQL` · `Redis` |
| **[RateCap](https://github.com/sairam0424/RateCap)** · `347 commits` | Faithful open-source recreation of Stripe's four-tier rate-limiter and load-shedder architecture, built as a hybrid core-engine + sidecar system.<br>`Go` · `API Gateway` · `Distributed Systems` |

#### 🤖 Agent Frameworks & Infrastructure

| Project | What it is & Tech |
|---------|-------------------|
| **[MindForge](https://github.com/sairam0424/MindForge)** · `1,829 commits` | Agentic-intelligence framework for Claude Code — v12.0.0 ships 221 slash commands, 164 specialized subagents, 354 skills, 216 personas, and 35 dynamic workflows, plus hooks, governance, cost-aware model routing, and true wave (parallel) execution. Streaming WebSocket SDK. Ships as `npx mindforge-cc` (3K+ monthly npm downloads).<br>`Node.js` · `TypeScript` · `MCP` · `sql.js` |
| **Agent-Forge** · `209 commits` *(private)* | Framework-agnostic, self-improving AI agent infrastructure — a Karpathy-style propose/eval/score/commit-or-revert loop over a mutable markdown agent spec (`AGENT.md`), git-versioned, with an LLM-judge eval harness and held-out validation to guard against overfitting.<br>`Python` · `FastAPI` · `pgvector` · `Celery` · `MCP` · `Docker` |
| **[ContextOS](https://github.com/sairam0424/ContextOS)** · `235 commits` | Intelligence layer for autonomous AI agents — SQLite/vector indexing, multi-agent orchestration, and resilience. Ships as core/CLI/MCP npm packages (`@context-os/*`) plus a spatial dashboard.<br>`TypeScript` · `SQLite` · `vector search` · `MCP` · `React` · `Three.js` |

#### 🏢 Organization Projects — [kelvran](https://github.com/kelvran) & [mcpsmiths](https://github.com/mcpsmiths)

| Project | What it is & Tech |
|---------|-------------------|
| **[kelvran/gateway](https://github.com/kelvran/gateway)** · `867 commits` | Unified AI infrastructure platform — LLM gateway with an embedded multi-layer cache, plus an independently-versioned `evals` subsystem.<br>`Go` |
| **[mcpsmiths/tracehub-mcp](https://github.com/mcpsmiths/tracehub-mcp)** · `335 commits` | MCP server for querying OpenTelemetry traces across multiple observability backends (Jaeger, Tempo, Traceloop, Datadog) for LLM application debugging.<br>`Python` · `MCP` · `OpenTelemetry` |
| **[mcpsmiths/cost-guard-mcp](https://github.com/mcpsmiths/cost-guard-mcp)** · `233 commits` | Pre-flight query cost and result-size guardrails for AI agents across BigQuery, Snowflake, and Databricks.<br>`Python` · `MCP` |

#### 🛠️ Tooling & Lab

| Project | What it is & Tech |
|---------|-------------------|
| **[CommandVault](https://github.com/sairam0424/CommandVault)** · `198 commits` | Universal AI command manager — browse/search/organize slash commands, skills, agents, plugins, rules, and hooks across Claude Code, Cursor, Copilot, Windsurf, and Aider. Indexes 350+ items via a VS Code extension, an 18-command CLI, and a three-tier search engine.<br>`TypeScript` · `VS Code Extension` · `CLI` · `SQLite` |
| **[Inkforge](https://github.com/sairam0424/Inkforge)** · `129 commits` | AI-powered article generation system — notes/topic/code → human-readable Markdown articles, published to Dev.to, Hashnode, Medium & more.<br>`TypeScript` · `Anthropic` · `AWS Bedrock` |
| **[Not-Humans-Lab](https://github.com/sairam0424/not-humans-lab)** | Umbrella docs tying together the Not-Humans-Lab suite: [daily-dose](https://github.com/sairam0424/daily-dose) (`241 commits`, AI-curated tech digest) and [nh-deck](https://github.com/sairam0424/nh-deck) (`58 commits`, Markdown slide-deck CLI), plus [nh-skills](https://github.com/sairam0424/nh-skills) (Not-Humans skills for Claude Code, shipping `nh-chaos-monkey`).<br>`TypeScript` · `Astro` · `CLI` |
| **Not-Humans** · `400 commits` *(private)* | Thin root workspace federating independent AI-infra sub-projects (SkillStack, Deep-Research, Agent-Hub, rate-limit-observatory) — polyglot Turborepo/pnpm + Next.js, Python (uv + Temporal + FastAPI), and Go services with a Qdrant vector store.<br>`TypeScript` · `Python` · `Go` · `Temporal` · `Qdrant` |

#### 🌐 Portfolio & Edge Projects

| Project | What it is & Tech |
|---------|-------------------|
| **[anvilry](https://github.com/sairam0424/anvilry)** · `987 commits` | Engineering portfolio with four switchable experiences over one content source — SSG classic site, AI concierge chat (RAG-grounded, AWS Bedrock), WebGL Build Graph, and a keyboard-native developer terminal. Exposes a read-only MCP server.<br>`Next.js 16` · `React 19` · `TypeScript` · `Tailwind v4` · `R3F` |
| **[Thunderboard-Labs](https://github.com/sairam0424/Thunderboard-Labs)** · `38 commits` | On-device TinyML on the Silicon Labs Thunderboard Sense 2 (EFR32MG12, no NPU) — an 85%-accurate IMU gesture recognizer running fully on-chip at ~87.5ms.<br>`Embedded ML` · `Cortex-M4` · `Edge Impulse` |

---

### 🔌 MCP Servers

Five Model Context Protocol servers, spanning agent orchestration, shell execution, code search, distributed tracing, and query-cost guardrails:

| Server | What it connects | Install |
|---|---|---|
| [`mindforge-mcp-server`](https://github.com/sairam0424/MindForge) | The MindForge engine over MCP — knowledge graph, project health, audit log | `npx mindforge-mcp-server` |
| [`@ag-bash/mcp-server`](https://github.com/sairam0424/ag-bash) | AI-native sandboxed bash — agents get a real, observable shell | `npx @ag-bash/mcp-server` |
| [`trelix-mcp`](https://pypi.org/project/trelix-mcp/) | Semantic code search for Claude Code, Cursor, Windsurf | `pip install trelix-mcp` |
| [`tracehub-mcp`](https://pypi.org/project/tracehub-mcp/) | Query distributed traces across Jaeger, Tempo, Traceloop, Datadog | `uvx tracehub-mcp` |
| [`cost-guard-mcp`](https://pypi.org/project/cost-guard-mcp/) | Pre-flight cost/result-size guardrails for BigQuery, Snowflake, Databricks | `uvx cost-guard-mcp` |

Full details (versions, downloads, license) are in the Open Source Packages table below; also browsable on the [official MCP Registry](https://registry.modelcontextprotocol.io).

---

### 🔥 Recent Highlights

- **MindForge v12.0.0** (2026-09-24) — described in its changelog as the first release aimed at real external users; a second, self-run 8-agent release-readiness audit found 1 CRITICAL and 4 HIGH findings (a misleading install banner, a script crash and missing regression tests; none a vulnerability), all fixed before the tag.
- **trelix v3.4.1** (2026-09-27) — closed a CRITICAL symlink-following vulnerability that could leak local secrets to a third-party vision API, alongside shipping new raster-image indexing with LLM vision captioning (v3.4.0).
- **ag-bash** (2026-09-24 to 2026-09-25) — got the Ubuntu, macOS and Windows test jobs green by fixing Windows path-handling bugs and a macOS test-runner memory leak, then merged a 9-phase backlog to main that included MCP tool-output sanitization and a default flip of `destructivePolicy` from warn to block.
- **Tombstone v2.0.1** (2026-09-09) — shipped after running the full v2.0.0 stack locally (Postgres, PgBouncer, Redis, gateway, evaluator and a headless browser on the dashboard) surfaced 10 previously undiscovered bugs, the most severe being PgBouncer transaction-pooling races under concurrent load.
- **ContextOS (@context-os/core 1.13.2)** (2026-05-25) — moved the Gemini API key out of the request URL into a header so it no longer appears in URLs or logs, and added MCP prompts, a `graph_query` tool and agent-to-agent messaging (`workspace_notify`).
- **kelvran** (2026-09-21 to 09-22) — 5 releases in two days (gateway v0.14.0→v0.14.2, evals v0.10.0→v0.10.1) fixing 2 CRITICAL + a HIGH-severity SSE error-swallowing bug found via back-to-back self-run audits, alongside a pilot against real AWS Bedrock.
- **mcpsmiths/cost-guard-mcp v0.2.0** (2026-09-17) — first release with a third query-cost engine (Databricks) and a fix for a CRITICAL secret-redaction bug (only the first word of a multi-word secret was redacted) found by a full-repo audit, raising coverage to 98.4%.
- **mcpsmiths/tracehub-mcp v0.2.2** (2026-09-12) — a live end-to-end run against a real Jaeger container and the published package found that spans carrying `gen_ai.response.finish_reasons` were silently dropped from Jaeger and Tempo results; fixed in v0.2.2, 45 minutes after v0.2.1.
- **CNCF OpenFeature** — added Tombstone to the interested-organizations list in the community repo of OpenFeature, a CNCF Incubating project ([PR #554](https://github.com/open-feature/community/pull/554), merged 2026-08-18).

---

<p align="center">
  <a href="https://github.com/sairam0424/trelix/releases/latest"><img src="https://img.shields.io/github/v/release/sairam0424/trelix?label=trelix" alt="trelix latest release" /></a>
  <a href="https://github.com/sairam0424/MindForge/releases/latest"><img src="https://img.shields.io/github/v/release/sairam0424/MindForge?label=MindForge" alt="MindForge latest release" /></a>
  <a href="https://github.com/sairam0424/Tombstone/releases/latest"><img src="https://img.shields.io/github/v/release/sairam0424/Tombstone?label=Tombstone" alt="Tombstone latest release" /></a>
  <a href="https://github.com/sairam0424/RateCap/releases/latest"><img src="https://img.shields.io/github/v/release/sairam0424/RateCap?label=RateCap" alt="RateCap latest release" /></a>
</p>

---

### 🏷️ Latest Releases

*Auto-updated weekly by [`update-latest-releases.yml`](.github/workflows/update-latest-releases.yml) from each project's release source: GitHub releases, except ag-bash (one release per package) and ContextOS (releases stop at v1.6.1), which use the npm registry.*

<!--START_SECTION:latest-releases-->
| Project | Latest release | Released | Source |
|---|---|---|---|
| [trelix](https://github.com/sairam0424/trelix) | [v3.5.1](https://github.com/sairam0424/trelix/releases/tag/v3.5.1) | 2026-10-29 | GitHub |
| [MindForge](https://github.com/sairam0424/MindForge) | [v12.0.0](https://github.com/sairam0424/MindForge/releases/tag/v12.0.0) | 2026-09-24 | GitHub |
| [ag-bash](https://github.com/sairam0424/ag-bash) | [6.0.5](https://www.npmjs.com/package/@ag-bash/bash/v/6.0.5) | 2026-09-24 | npm |
| [ContextOS](https://github.com/sairam0424/ContextOS) | [1.13.2](https://www.npmjs.com/package/@context-os/core/v/1.13.2) | 2026-05-25 | npm |
| [CommandVault](https://github.com/sairam0424/CommandVault) | [v0.1.0](https://github.com/sairam0424/CommandVault/releases/tag/v0.1.0) | 2026-05-02 | GitHub |
| [Tombstone](https://github.com/sairam0424/Tombstone) | [v2.0.3](https://github.com/sairam0424/Tombstone/releases/tag/v2.0.3) | 2026-10-02 | GitHub |
| [RateCap](https://github.com/sairam0424/RateCap) | [v2.13.1](https://github.com/sairam0424/RateCap/releases/tag/v2.13.1) | 2026-09-02 | GitHub |
| [tracehub-mcp](https://github.com/mcpsmiths/tracehub-mcp) | [v0.13.2](https://github.com/mcpsmiths/tracehub-mcp/releases/tag/v0.13.2) | 2026-11-16 | GitHub |
| [cost-guard-mcp](https://github.com/mcpsmiths/cost-guard-mcp) | [v0.6.0](https://github.com/mcpsmiths/cost-guard-mcp/releases/tag/v0.6.0) | 2026-10-19 | GitHub |
| [kelvran/gateway](https://github.com/kelvran/gateway) | [v0.20.0](https://github.com/kelvran/gateway/releases/tag/gateway/v0.20.0) | 2026-10-15 | GitHub |
| [kelvran/evals](https://github.com/kelvran/gateway) | [v0.10.1](https://github.com/kelvran/gateway/releases/tag/evals/v0.10.1) | 2026-09-22 | GitHub |
<!--END_SECTION:latest-releases-->

---

### 📡 Recent Activity

<!--START_SECTION:activity-->
1. 🗣 Commented on [#27](https://github.com/sairam0424/yakiire/issues/27#issuecomment-7875809797) in [sairam0424/yakiire](https://github.com/sairam0424/yakiire)
2. 🚀 Published release [Kaan 0.5.0](https://github.com/sairam0424/kaan-machine-health/releases/tag/v0.5.0) in [sairam0424/kaan-machine-health](https://github.com/sairam0424/kaan-machine-health)
3. 🎉 Merged PR [#5](https://github.com/sairam0424/kaan-machine-health/pull/5) in [sairam0424/kaan-machine-health](https://github.com/sairam0424/kaan-machine-health)
4. 🎉 Merged PR [#8](https://github.com/sairam0424/kaan-machine-health/pull/8) in [sairam0424/kaan-machine-health](https://github.com/sairam0424/kaan-machine-health)
5. 💪 Opened PR [#8](https://github.com/sairam0424/kaan-machine-health/pull/8) in [sairam0424/kaan-machine-health](https://github.com/sairam0424/kaan-machine-health)
<!--END_SECTION:activity-->

---

### 📈 Track Record

*Auto-updated weekly by [`update-track-record.yml`](.github/workflows/update-track-record.yml).*

<!--START_SECTION:track-record-->
| Metric | Value |
|---|---|
| Versioned releases shipped | **196** across 11 projects |
| PRs merged (career total) | **2,107** |
| Repositories contributed to | **66** (all-time, all contribution types) |
| Contributions (last 12 months) | **14.2K+** |
<!--END_SECTION:track-record-->

---

### 🛡️ Security Posture

Live [OSSF Scorecard](https://scorecard.dev) scores — an automated, independent audit (branch protection, pinned dependencies, SAST, vulnerability history, and more) that requires zero setup on my end; it scans any public repo. Shown for every repo featured on this page, across my personal account and the kelvran/mcpsmiths orgs, that OSSF has scanned so far, unfiltered — including the ones that score lower, since that's the honest picture:

| Repo | OSSF Scorecard |
|---|---|
| [kelvran/gateway](https://github.com/kelvran/gateway) | [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/kelvran/gateway/badge)](https://scorecard.dev/viewer/?uri=github.com/kelvran/gateway) |
| [ag-bash](https://github.com/sairam0424/ag-bash) | [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/sairam0424/ag-bash/badge)](https://scorecard.dev/viewer/?uri=github.com/sairam0424/ag-bash) |
| [anvilry](https://github.com/sairam0424/anvilry) | [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/sairam0424/anvilry/badge)](https://scorecard.dev/viewer/?uri=github.com/sairam0424/anvilry) |
| [mcpsmiths/cost-guard-mcp](https://github.com/mcpsmiths/cost-guard-mcp) | [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/mcpsmiths/cost-guard-mcp/badge)](https://scorecard.dev/viewer/?uri=github.com/mcpsmiths/cost-guard-mcp) |
| [Inkforge](https://github.com/sairam0424/Inkforge) | [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/sairam0424/Inkforge/badge)](https://scorecard.dev/viewer/?uri=github.com/sairam0424/Inkforge) |
| [RateCap](https://github.com/sairam0424/RateCap) | [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/sairam0424/RateCap/badge)](https://scorecard.dev/viewer/?uri=github.com/sairam0424/RateCap) |
| [mcpsmiths/tracehub-mcp](https://github.com/mcpsmiths/tracehub-mcp) | [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/mcpsmiths/tracehub-mcp/badge)](https://scorecard.dev/viewer/?uri=github.com/mcpsmiths/tracehub-mcp) |
| [trelix](https://github.com/sairam0424/trelix) | [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/sairam0424/trelix/badge)](https://scorecard.dev/viewer/?uri=github.com/sairam0424/trelix) |
| [MindForge](https://github.com/sairam0424/MindForge) | [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/sairam0424/MindForge/badge)](https://scorecard.dev/viewer/?uri=github.com/sairam0424/MindForge) |
| [ContextOS](https://github.com/sairam0424/ContextOS) | [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/sairam0424/ContextOS/badge)](https://scorecard.dev/viewer/?uri=github.com/sairam0424/ContextOS) |
| [CommandVault](https://github.com/sairam0424/CommandVault) | [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/sairam0424/CommandVault/badge)](https://scorecard.dev/viewer/?uri=github.com/sairam0424/CommandVault) |
| [Tombstone](https://github.com/sairam0424/Tombstone) | [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/sairam0424/Tombstone/badge)](https://scorecard.dev/viewer/?uri=github.com/sairam0424/Tombstone) |
| [nh-deck](https://github.com/sairam0424/nh-deck) | [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/sairam0424/nh-deck/badge)](https://scorecard.dev/viewer/?uri=github.com/sairam0424/nh-deck) |
| [Thunderboard-Labs](https://github.com/sairam0424/Thunderboard-Labs) | [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/sairam0424/Thunderboard-Labs/badge)](https://scorecard.dev/viewer/?uri=github.com/sairam0424/Thunderboard-Labs) |

---

### 📦 Open Source Packages

| Package | Version | Downloads | License | Build |
|---|---|---|---|---|
| [`mindforge-cc`](https://www.npmjs.com/package/mindforge-cc) (npm) | [![mindforge-cc npm version](https://img.shields.io/npm/v/mindforge-cc.svg)](https://www.npmjs.com/package/mindforge-cc) | [![mindforge-cc npm downloads](https://img.shields.io/npm/dm/mindforge-cc.svg)](https://www.npmjs.com/package/mindforge-cc) | ![mindforge-cc license](https://img.shields.io/npm/l/mindforge-cc.svg) | [![MindForge CI status](https://github.com/sairam0424/MindForge/actions/workflows/mindforge-ci.yml/badge.svg)](https://github.com/sairam0424/MindForge/actions/workflows/mindforge-ci.yml) |
| [`mindforge-mcp-server`](https://www.npmjs.com/package/mindforge-mcp-server) (npm) | [![mindforge-mcp-server npm version](https://img.shields.io/npm/v/mindforge-mcp-server.svg)](https://www.npmjs.com/package/mindforge-mcp-server) | [![mindforge-mcp-server npm downloads](https://img.shields.io/npm/dm/mindforge-mcp-server.svg)](https://www.npmjs.com/package/mindforge-mcp-server) | ![mindforge-mcp-server license](https://img.shields.io/npm/l/mindforge-mcp-server.svg) | *(same pipeline as mindforge-cc)* |
| [`@ag-bash/bash`](https://www.npmjs.com/package/@ag-bash/bash) (npm) | [![@ag-bash/bash npm version](https://img.shields.io/npm/v/@ag-bash/bash.svg)](https://www.npmjs.com/package/@ag-bash/bash) | [![@ag-bash/bash npm downloads](https://img.shields.io/npm/dm/@ag-bash/bash.svg)](https://www.npmjs.com/package/@ag-bash/bash) | ![@ag-bash/bash license](https://img.shields.io/npm/l/@ag-bash/bash.svg) | [![ag-bash CI status](https://github.com/sairam0424/ag-bash/actions/workflows/tests.yml/badge.svg?branch=develop)](https://github.com/sairam0424/ag-bash/actions/workflows/tests.yml) |
| [`@ag-bash/mcp-server`](https://www.npmjs.com/package/@ag-bash/mcp-server) (npm) | [![@ag-bash/mcp-server npm version](https://img.shields.io/npm/v/@ag-bash/mcp-server.svg)](https://www.npmjs.com/package/@ag-bash/mcp-server) | [![@ag-bash/mcp-server npm downloads](https://img.shields.io/npm/dm/@ag-bash/mcp-server.svg)](https://www.npmjs.com/package/@ag-bash/mcp-server) | ![@ag-bash/mcp-server license](https://img.shields.io/npm/l/@ag-bash/mcp-server.svg) | *(same monorepo as @ag-bash/bash)* |
| [`@ag-bash/agent-bridge`](https://www.npmjs.com/package/@ag-bash/agent-bridge) (npm) | [![@ag-bash/agent-bridge npm version](https://img.shields.io/npm/v/@ag-bash/agent-bridge.svg)](https://www.npmjs.com/package/@ag-bash/agent-bridge) | [![@ag-bash/agent-bridge npm downloads](https://img.shields.io/npm/dm/@ag-bash/agent-bridge.svg)](https://www.npmjs.com/package/@ag-bash/agent-bridge) | ![@ag-bash/agent-bridge license](https://img.shields.io/npm/l/@ag-bash/agent-bridge.svg) | *(same monorepo as @ag-bash/bash)* |
| [`@context-os/core`](https://www.npmjs.com/package/@context-os/core) (npm) | [![@context-os/core npm version](https://img.shields.io/npm/v/@context-os/core.svg)](https://www.npmjs.com/package/@context-os/core) | [![@context-os/core npm downloads](https://img.shields.io/npm/dm/@context-os/core.svg)](https://www.npmjs.com/package/@context-os/core) | *(registry `license` field is null — pending fix)* | *(CI omitted — no green run in 19 attempts on develop, 2026-06-12 to 2026-11-06; last commit 2026-11-06)* |
| [`@context-os/cli`](https://www.npmjs.com/package/@context-os/cli) (npm) | [![@context-os/cli npm version](https://img.shields.io/npm/v/@context-os/cli.svg)](https://www.npmjs.com/package/@context-os/cli) | [![@context-os/cli npm downloads](https://img.shields.io/npm/dm/@context-os/cli.svg)](https://www.npmjs.com/package/@context-os/cli) | *(same registry gap as @context-os/core)* | *(same pipeline as @context-os/core)* |
| [`@context-os/mcp`](https://www.npmjs.com/package/@context-os/mcp) (npm) | [![@context-os/mcp npm version](https://img.shields.io/npm/v/@context-os/mcp.svg)](https://www.npmjs.com/package/@context-os/mcp) | [![@context-os/mcp npm downloads](https://img.shields.io/npm/dm/@context-os/mcp.svg)](https://www.npmjs.com/package/@context-os/mcp) | *(same registry gap as @context-os/core)* | *(same pipeline as @context-os/core)* |
| [`trelix`](https://pypi.org/project/trelix/) (PyPI) | [![trelix PyPI version](https://img.shields.io/pypi/v/trelix.svg)](https://pypi.org/project/trelix/) | [![trelix PyPI downloads](https://static.pepy.tech/badge/trelix)](https://pepy.tech/project/trelix) | ![trelix license](https://img.shields.io/pypi/l/trelix.svg) | [![trelix CI status](https://github.com/sairam0424/trelix/actions/workflows/ci.yml/badge.svg)](https://github.com/sairam0424/trelix/actions/workflows/ci.yml) |
| [`trelix-mcp`](https://pypi.org/project/trelix-mcp/) (PyPI) | [![trelix-mcp PyPI version](https://img.shields.io/pypi/v/trelix-mcp.svg)](https://pypi.org/project/trelix-mcp/) | [![trelix-mcp PyPI downloads](https://static.pepy.tech/badge/trelix-mcp)](https://pepy.tech/project/trelix-mcp) | ![trelix-mcp license](https://img.shields.io/pypi/l/trelix-mcp.svg) | *(same release train as trelix)* |
| [`trelix-langchain`](https://pypi.org/project/trelix-langchain/) (PyPI) | [![trelix-langchain PyPI version](https://img.shields.io/pypi/v/trelix-langchain.svg)](https://pypi.org/project/trelix-langchain/) | [![trelix-langchain PyPI downloads](https://static.pepy.tech/badge/trelix-langchain)](https://pepy.tech/project/trelix-langchain) | ![trelix-langchain license](https://img.shields.io/pypi/l/trelix-langchain.svg) | *(same release train as trelix)* |
| [`trelix-llama-index`](https://pypi.org/project/trelix-llama-index/) (PyPI) | [![trelix-llama-index PyPI version](https://img.shields.io/pypi/v/trelix-llama-index.svg)](https://pypi.org/project/trelix-llama-index/) | [![trelix-llama-index PyPI downloads](https://static.pepy.tech/badge/trelix-llama-index)](https://pepy.tech/project/trelix-llama-index) | ![trelix-llama-index license](https://img.shields.io/pypi/l/trelix-llama-index.svg) | *(same release train as trelix)* |
| [`tracehub-mcp`](https://pypi.org/project/tracehub-mcp/) (PyPI) | [![tracehub-mcp PyPI version](https://img.shields.io/pypi/v/tracehub-mcp.svg)](https://pypi.org/project/tracehub-mcp/) | [![tracehub-mcp PyPI downloads](https://static.pepy.tech/badge/tracehub-mcp)](https://pepy.tech/project/tracehub-mcp) | ![tracehub-mcp license](https://img.shields.io/pypi/l/tracehub-mcp.svg) | *(mcpsmiths org project)* |
| [`cost-guard-mcp`](https://pypi.org/project/cost-guard-mcp/) (PyPI) | [![cost-guard-mcp PyPI version](https://img.shields.io/pypi/v/cost-guard-mcp.svg)](https://pypi.org/project/cost-guard-mcp/) | [![cost-guard-mcp PyPI downloads](https://static.pepy.tech/badge/cost-guard-mcp)](https://pepy.tech/project/cost-guard-mcp) | ![cost-guard-mcp license](https://img.shields.io/pypi/l/cost-guard-mcp.svg) | *(mcpsmiths org project)* |
| [`@commandvault/cli`](https://www.npmjs.com/package/@commandvault/cli) (npm) | [![@commandvault/cli npm version](https://img.shields.io/npm/v/@commandvault/cli.svg)](https://www.npmjs.com/package/@commandvault/cli) | [![@commandvault/cli npm downloads](https://img.shields.io/npm/dm/@commandvault/cli.svg)](https://www.npmjs.com/package/@commandvault/cli) | ![@commandvault/cli license](https://img.shields.io/npm/l/@commandvault/cli.svg) | *(also on the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=nothumanslabs.commandvault-ai))* |

*Also distributed via: Homebrew (`brew install sairam0424/tap/ag-bash`, `brew install sairam0424/tap/mindforge`) · [MCP Registry](https://registry.modelcontextprotocol.io) (mindforge-mcp-server, @ag-bash/mcp-server, trelix-mcp, tracehub-mcp, cost-guard-mcp).*

---

<h3 align="left">Connect with me:</h3>

<p align="left">
  <a href="https://codepen.io/sairam0000" aria-label="Sairam's CodePen profile">
    <img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/5ae90bfcbd7ab2f69809b094601f7975c32ae077/src/images/icons/Social/codepen.svg" height="30" alt="CodePen"/>
  </a>&nbsp;&nbsp;
  <a href="https://dev.to/sai_ram_0000" aria-label="Sairam's Dev.to profile">
    <img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/5ae90bfcbd7ab2f69809b094601f7975c32ae077/src/images/icons/Social/devto.svg" height="30" alt="Dev.to"/>
  </a>&nbsp;&nbsp;
  <a href="https://sairam0000.substack.com" aria-label="Sairam's Substack newsletter">
    <img src="https://wsrv.nl/?url=cdn.jsdelivr.net/npm/simple-icons@16.38.0/icons/substack.svg&bg=white&w=120" height="30" alt="Substack"/>
  </a>&nbsp;&nbsp;
  <a href="https://sairam0000.hashnode.dev" aria-label="Sairam's Hashnode blog">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://wsrv.nl/?url=raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/5ae90bfcbd7ab2f69809b094601f7975c32ae077/src/images/icons/Social/hashnode.svg&filt=negate&w=120" />
      <img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/5ae90bfcbd7ab2f69809b094601f7975c32ae077/src/images/icons/Social/hashnode.svg" height="30" alt="Hashnode"/>
    </picture>
  </a>&nbsp;&nbsp;
  <a href="https://linkedin.com/in/sairam0424" aria-label="Sairam's LinkedIn profile">
    <img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/5ae90bfcbd7ab2f69809b094601f7975c32ae077/src/images/icons/Social/linked-in-alt.svg" height="30" alt="LinkedIn"/>
  </a>&nbsp;&nbsp;
  <a href="https://stackoverflow.com/users/18016584/sai-ram" aria-label="Sairam's Stack Overflow profile">
    <img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/5ae90bfcbd7ab2f69809b094601f7975c32ae077/src/images/icons/Social/stack-overflow.svg" height="30" alt="Stack Overflow"/>
  </a>&nbsp;&nbsp;
  <a href="https://kaggle.com/sairam0000" aria-label="Sairam's Kaggle profile">
    <img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/5ae90bfcbd7ab2f69809b094601f7975c32ae077/src/images/icons/Social/kaggle.svg" height="30" alt="Kaggle"/>
  </a>&nbsp;&nbsp;
  <a href="https://medium.com/@uggesairam0000" aria-label="Sairam's Medium blog">
    <img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/5ae90bfcbd7ab2f69809b094601f7975c32ae077/src/images/icons/Social/medium.svg" height="30" alt="Medium"/>
  </a>&nbsp;&nbsp;
  <a href="https://www.codechef.com/users/sairam_056" aria-label="Sairam's CodeChef profile">
    <img src="https://wsrv.nl/?url=cdn.jsdelivr.net/npm/simple-icons@3.1.0/icons/codechef.svg&bg=white&w=120" height="30" alt="CodeChef"/>
  </a>&nbsp;&nbsp;
  <a href="https://www.hackerrank.com/uggesairam0000" aria-label="Sairam's HackerRank profile">
    <img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/5ae90bfcbd7ab2f69809b094601f7975c32ae077/src/images/icons/Social/hackerrank.svg" height="30" alt="HackerRank"/>
  </a>&nbsp;&nbsp;
  <a href="https://codeforces.com/profile/sairam_056" aria-label="Sairam's Codeforces profile">
    <img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/5ae90bfcbd7ab2f69809b094601f7975c32ae077/src/images/icons/Social/codeforces.svg" height="30" alt="Codeforces"/>
  </a>&nbsp;&nbsp;
  <a href="https://www.leetcode.com/sairam_056" aria-label="Sairam's LeetCode profile">
    <img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/5ae90bfcbd7ab2f69809b094601f7975c32ae077/src/images/icons/Social/leet-code.svg" height="30" alt="LeetCode"/>
  </a>&nbsp;&nbsp;
</p>

---

### 🛠 Tech Stack

<div>
<table> <tr> <td align="center" width="96"> <img alt="Python" src="https://skillicons.dev/icons?i=python" width="65" height="65" /> <br>Python </td> <td align="center" width="96"> <img alt="React" src="https://skillicons.dev/icons?i=react" width="65" height="65" /> <br>React </td> <td align="center" width="96"> <img src="https://skillicons.dev/icons?i=github" width="65" height="65" alt="GitHub" /> <br>GitHub </td> <td align="center" width="96"> <img alt="Go" src="https://skillicons.dev/icons?i=go" width="65" height="65" /> <br>Go </td> <td align="center" width="96"> <img alt="FastAPI" src="https://skillicons.dev/icons?i=fastapi" width="65" height="65" /> <br>FastAPI </td> <td align="center" width="96"> <img alt="Flask" src="https://skillicons.dev/icons?i=flask" width="65" height="65" /> <br>Flask </td> <td align="center" width="96"> <img alt="Django" src="https://skillicons.dev/icons?i=django" width="65" height="65" /> <br>Django </td> </tr> <tr> <td align="center" width="96"> <img alt="Node.js" src="https://skillicons.dev/icons?i=nodejs" width="65" height="65" /> <br>Node.js </td> <td align="center" width="96"> <img alt="GraphQL" src="https://skillicons.dev/icons?i=graphql" width="65" height="65" /> <br>GraphQL </td> <td align="center" width="96"> <img alt="PostgreSQL" src="https://skillicons.dev/icons?i=postgres" width="65" height="65" /> <br>PostgreSQL </td> <td align="center" width="96"> <img alt="DynamoDB" src="https://skillicons.dev/icons?i=dynamodb" width="65" height="65" /> <br>DynamoDB </td> <td align="center" width="96"> <img alt="MongoDB" src="https://skillicons.dev/icons?i=mongodb" width="65" height="65" /> <br>MongoDB </td> <td align="center" width="96"> <img alt="Elasticsearch" src="https://skillicons.dev/icons?i=elasticsearch" width="65" height="65" /> <br>Elasticsearch </td> <td align="center" width="96"> <img src="https://skillicons.dev/icons?i=mysql" alt="MySQL" width="65" height="65" /> <br>MySQL </td> </tr> <tr> <td align="center" width="96"> <img alt="Redis" src="https://skillicons.dev/icons?i=redis" width="65" height="65" /> <br>Redis </td> <td align="center" width="96"> <img alt="Kafka" src="https://skillicons.dev/icons?i=kafka" width="65" height="65" /> <br>Kafka </td> <td align="center" width="96"> <img alt="Docker" src="https://skillicons.dev/icons?i=docker" width="65" height="65" /> <br>Docker </td> <td align="center" width="96"> <img alt="Kubernetes" src="https://skillicons.dev/icons?i=kubernetes" width="65" height="65" /> <br>Kubernetes </td> <td align="center" width="96"> <img alt="Terraform" src="https://skillicons.dev/icons?i=terraform" width="65" height="65" /> <br>Terraform </td> <td align="center" width="96"> <img alt="AWS" src="https://skillicons.dev/icons?i=aws" width="65" height="65" /> <br>AWS </td> <td align="center" width="96"> <img alt="Azure" src="https://skillicons.dev/icons?i=azure" width="65" height="65" /> <br>Azure </td> </tr> <tr> <td align="center" width="96"> <img alt="Prometheus" src="https://skillicons.dev/icons?i=prometheus" width="65" height="65" /> <br>Prometheus </td> <td align="center" width="96"> <img alt="Grafana" src="https://skillicons.dev/icons?i=grafana" width="65" height="65" /> <br>Grafana </td> <td align="center" width="96"> <img alt="Linux" src="https://skillicons.dev/icons?i=linux" width="65" height="65" /> <br>Linux </td> <td align="center" width="96"> <img alt="Nginx" src="https://skillicons.dev/icons?i=nginx" width="65" height="65" /> <br>Nginx </td> <td align="center" width="96"> <img alt="Next.js" src="https://skillicons.dev/icons?i=nextjs" width="65" height="65" /> <br>Next.js </td> <td align="center" width="96"> <img alt="Angular" src="https://skillicons.dev/icons?i=angular" width="65" height="65" /> <br>Angular </td> <td align="center" width="96"> <img alt="Tailwind CSS" src="https://skillicons.dev/icons?i=tailwind" width="65" height="65" /> <br>Tailwind CSS </td> </tr>

<tr>
 <td align="center" width="96">
        <img src="https://skillicons.dev/icons?i=js" alt="JavaScript" width="65" height="65" />
      <br>JavaScript
    </td>
    <td align="center" width="96">
        <img src="https://skillicons.dev/icons?i=webpack" alt="Webpack" width="65" height="65" />
      <br>Webpack
    </td>
    <td align="center" width="96">
        <img src="https://skillicons.dev/icons?i=ts" alt="TypeScript" width="65" height="65" />
      <br>TypeScript
    </td>
      <td align="center" width="90">
        <img alt="Redux" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/redux.png"/>
        <br><sub><b>Redux</b></sub>
      </td>
    <td align="center" width="90">
        <img alt="Playwright" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/playwright.png"/>
        <br><sub><b>Playwright</b></sub>
      </td>
      <td align="center" width="90">
        <img alt="RabbitMQ" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/rabbitmq.png"/>
        <br><sub><b>RabbitMQ</b></sub>
      </td>
        <td align="center" width="90">
        <img alt="Swagger" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/swagger.png"/>
        <br><sub><b>Swagger</b></sub>
      </td>

</tr>
    <tr>
      <td align="center" width="90">
        <img width="65" src="https://wsrv.nl/?url=raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/websocket.png&bg=white" alt="WebSocket"/>
        <br><sub><b>WebSocket</b></sub>
      </td>
      <td align="center" width="90">
        <img alt="gRPC" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/grpc.png"/>
        <br><sub><b>gRPC</b></sub>
      </td>
      <td align="center" width="90">
        <img alt="Git" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/git.png"/>
        <br><sub><b>Git</b></sub>
      </td>
      <td align="center" width="90">
        <img alt="Postman" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/postman.png"/>
        <br><sub><b>Postman</b></sub>
      </td>
      <td align="center" width="90">
        <img alt="Jira" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/jira.png"/>
        <br><sub><b>Jira</b></sub>
      </td>
      <td align="center" width="90">
        <img alt="Jupyter" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/jupyter_notebook.png"/>
        <br><sub><b>Jupyter</b></sub>
      </td>
      <td align="center" width="90">
        <img alt="Sass" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/sass.png"/>
        <br><sub><b>Sass</b></sub>
      </td>
    </tr>
    <tr>
      <td align="center" width="90">
        <img alt="Firebase" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/firebase.png"/>
        <br><sub><b>Firebase</b></sub>
      </td>
      <td align="center" width="90">
        <img alt="Supabase" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/supabase.png"/>
        <br><sub><b>Supabase</b></sub>
      </td>
      <td align="center" width="90">
        <img alt="Material UI" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/material_ui.png"/>
        <br><sub><b>Material UI</b></sub>
      </td>
      <td align="center" width="90">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://wsrv.nl/?url=raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/shadcn_ui.png&filt=negate" />
          <img width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/shadcn_ui.png" alt="shadcn/ui"/>
        </picture>
        <br><sub><b>ShadCN UI</b></sub>
      </td>
      <td align="center" width="90">
        <img alt="Vue.js" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/vue_js.png"/>
        <br><sub><b>Vue.js</b></sub>
      </td>
      <td align="center" width="90">
        <img alt="npm" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/npm.png"/>
        <br><sub><b>npm</b></sub>
      </td>
        <td align="center" width="90">
        <img alt="Hadoop" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/hadoop.png"/>
        <br><sub><b>Hadoop</b></sub>
      </td>
    </tr>
    <tr>
      <td align="center" width="90">
        <img alt="Bun.js" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/bun_js.png"/>
        <br><sub><b>Bun.js</b></sub>
      </td>
      <td align="center" width="90">
        <img alt="Vite" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/vite.png"/>
        <br><sub><b>Vite</b></sub>
      </td>
      <td align="center" width="90">
        <img alt="NumPy" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/numpy.png"/>
        <br><sub><b>NumPy</b></sub>
      </td>
      <td align="center" width="90">
        <img alt="Pandas" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/pandas.png"/>
        <br><sub><b>Pandas</b></sub>
      </td>
        <td align="center" width="90">
        <img alt="TensorFlow" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/tensorflow.png"/>
        <br><sub><b>TensorFlow</b></sub>
      </td>
      <td align="center" width="90">
        <img alt="Neo4j" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/neo4j.png"/>
        <br><sub><b>Neo4j</b></sub>
      </td>
      <td align="center" width="90">
        <img alt="Cassandra" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/cassandra.png"/>
        <br><sub><b>Cassandra</b></sub>
      </td>
    </tr>
    <tr>
      <td align="center" width="90">
        <img alt="Bash" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/bash.png"/>
        <br><sub><b>Bash</b></sub>
      </td>
      <td align="center" width="90">
        <img alt="Loki" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/loki.png"/>
        <br><sub><b>Loki</b></sub>
      </td>
      <td align="center" width="90">
        <img alt="GCP" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/gcp.png"/>
        <br><sub><b>GCP</b></sub>
      </td>
      <td align="center" width="90">
        <img alt="LangChain" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/langchain_icon.png"/>
        <br><sub><b>LangChain</b></sub>
      </td>
      <td align="center" width="90">
        <img alt="Apache Spark" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/apache_spark.png"/>
        <br><sub><b>Apache Spark</b></sub>
      </td>
      <td align="center" width="90">
        <img alt="MATLAB" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/matlab.png"/>
        <br><sub><b>MATLAB</b></sub>
      </td>
      <td align="center" width="90">
        <img alt="Selenium" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/selenium.png"/>
        <br><sub><b>Selenium</b></sub>
      </td>
    </tr>
    <tr>
      <td align="center" width="90">
        <img alt="MCP" width="65" src="./assets/icons/mcp.svg"/>
        <br><sub><b>MCP</b></sub>
      </td>
      <td align="center" width="90">
        <img alt="Claude Code" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/claude_code.png"/>
        <br><sub><b>Claude Code</b></sub>
      </td>
      <td align="center" width="90">
        <img alt="OpenTelemetry" width="65" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/ae665cf9136a4918916457c1fdb953400ca93967/icons/opentelemetry.png"/>
        <br><sub><b>OpenTelemetry</b></sub>
      </td>
      <td align="center" width="90">
        <img alt="SQLite" width="65" src="https://skillicons.dev/icons?i=sqlite"/>
        <br><sub><b>SQLite</b></sub>
      </td>
      <td align="center" width="90">
        <img alt="WebAssembly" width="65" src="https://skillicons.dev/icons?i=wasm"/>
        <br><sub><b>WebAssembly</b></sub>
      </td>
      <td align="center" width="90">
        <img alt="pnpm" width="65" src="https://skillicons.dev/icons?i=pnpm"/>
        <br><sub><b>pnpm</b></sub>
      </td>
      <td align="center" width="90">
        <img alt="VS Code" width="65" src="https://skillicons.dev/icons?i=vscode"/>
        <br><sub><b>VS Code</b></sub>
      </td>
    </tr>

</table>


</div>

---

### 🏆 Competitive Programming

- 🥇 **Google Code Jam 2023 — AIR 420 (3,687 / 85,000+)**
- 🏅 Meta Hacker Cup 2022 — Global Rank 4,048 / 70,000+
- 🏅 Flipkart Grid 2022 — Rank 1,325 / 40,000+
- 👨‍🏫 Mentored 250+ students in Data Structures & Algorithms
- 🏅 GitHub Achievements: [Pull Shark (gold)](https://github.com/sairam0424?tab=achievements), Pair Extraordinaire (gold), Quickdraw, YOLO

---

### 📊 GitHub Stats

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=sairam0424&layout=compact&count_private=true&theme=radical&hide_border=true&repo=kelvran/gateway%2Cmcpsmiths/tracehub-mcp%2Cmcpsmiths/cost-guard-mcp" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=sairam0424&layout=compact&count_private=true&theme=default&hide_border=true&repo=kelvran/gateway%2Cmcpsmiths/tracehub-mcp%2Cmcpsmiths/cost-guard-mcp" />
  <img height="180em" src="https://github-stats-extended.vercel.app/api/top-langs/?username=sairam0424&layout=compact&count_private=true&theme=radical&hide_border=true&repo=kelvran/gateway%2Cmcpsmiths/tracehub-mcp%2Cmcpsmiths/cost-guard-mcp" alt="sairam0424's top GitHub languages by code volume" />
</picture>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=sairam0424&theme=radical&hide_border=true" />
  <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com?user=sairam0424&theme=default&hide_border=true" />
  <img src="https://streak-stats.demolab.com?user=sairam0424&theme=radical&hide_border=true" alt="sairam0424's current and longest GitHub contribution streak" />
</picture>

</div>

---

### ✍️ Latest Writing

<!-- BLOG-POST-LIST:START -->
- [nh-chaos-monkey 0.2.4: agents try to break one module in a git worktree](https://dev.to/sai_ram_0000/nh-chaos-monkey-024-agents-try-to-break-one-module-in-a-git-worktree-2a7a)
- [memory-arborist 0.1.2: a propose-only clean-up for Claude Code memory](https://dev.to/sai_ram_0000/memory-arborist-012-a-propose-only-clean-up-for-claude-code-memory-1db2)
- [Upgrading tracehub-mcp 0.13 and cost-guard-mcp 0.6: the defaults I changed and what to set](https://dev.to/sai_ram_0000/upgrading-tracehub-mcp-013-and-cost-guard-mcp-06-the-defaults-i-changed-and-what-to-set-39bb)
- [prompt-lift &lpar;An Claude Code Mod&rpar;:](https://medium.com/@uggesairam0000/prompt-lift-an-claude-code-mod-a154adaa75a9?source=rss-7f925a5f9f38------2)
- [prompt-lift v0.4.0: a Claude Code mod that turns a vague prompt into a specific one before you send it](https://dev.to/sai_ram_0000/prompt-lift-v040-a-claude-code-mod-that-turns-a-vague-prompt-into-a-specific-one-before-you-send-1gkg)
<!-- BLOG-POST-LIST:END -->

---

## 🏅 LeetCode Stats

<p align="center">
  <img src="https://leetcard.jacoblin.cool/sairam_056?theme=dark&font=Baloo%202&ext=heatmap" alt="LeetCode stats" />
</p>

---

### ⚡ Philosophy

> I build systems that scale, stream in real time, and survive production chaos.
> Multi-agent AI orchestration, event-driven backends, and open-source infrastructure are where I live — and competitive programming keeps the fundamentals sharp.

---

### ☕ Support Me

MindForge, trelix, ag-bash, and the other projects above are built and maintained solo, outside full-time work — if any of them save you time, a coffee is genuinely appreciated (never expected).

<p><a href="https://www.buymeacoffee.com/sairam"> <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" height="40" alt="Buy me a coffee"/></a>
<a href="https://ko-fi.com/sairam"> <img src="https://cdn.ko-fi.com/cdn/kofi3.png?v=3" height="40" alt="Ko-fi"/></a></p>

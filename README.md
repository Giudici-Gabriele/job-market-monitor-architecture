# Job Market Monitor — Architecture

A configurable job-posting monitor that queries public job aggregators, filters out the adjacent-but-irrelevant results with an LLM, and persists only what is new and pertinent — idempotently, so it can be re-run at any time without producing duplicates.

**Status:** built and operated in June 2026; end-to-end and idempotency tests passed. The infrastructure it ran on has since been decommissioned — this repository documents the design and what building it taught me.

> **About this repository.** This is a **documentation-only** repo. The system ran as a self-hosted [Dify](https://dify.ai) workflow on a private instance: its "source" is a visual graph plus a handful of Python nodes, so there is no application repo to browse and no demo to link. What follows is the architecture, the decisions behind it, and — more usefully — the problems that actually took time to solve. The Python in these pages is the code that ran.

---

## The problem

I built this to follow a job market without doing it by hand every week — running the same searches, re-reading the same postings, and still missing things. The obvious automation, a keyword alert, fails for a specific reason: **the interesting distinctions are semantic, not lexical.**

A keyword filter cannot tell "financial advisory *to companies*" from "financial advisory *to private individuals*". Both match the same words. Only one is relevant. That single distinction motivates the whole design: an LLM sits in the pipeline as a *judgement* step, not as a text generator.

**Which** jobs it follows is configuration rather than architecture, so the same pipeline re-points at a different field for the cost of editing some text (see [Configurability](#configurability)).

---

## Architecture

```mermaid
flowchart TD
    Start([Trigger · manual or cron]) --> Q1[HTTP GET · Query 1]
    Start --> Q2[HTTP GET · Query 2]
    Start --> Q3[HTTP GET · Query 3]

    Q1 --> P1[Code · Parse]
    Q2 --> P2[Code · Parse]
    Q3 --> P3[Code · Parse]

    P1 --> C[Code · Combine]
    P2 --> C
    P3 --> C

    C --> M[Code · In-memory dedup · MD5]
    M --> IT{{Iteration · per posting}}

    IT --> EX[Code · Extract fields]
    EX --> DC[HTTP GET · Dedup check]
    DC --> EQ[Code · Exists?]
    EQ --> IF1{Already stored?}

    IF1 -- yes --> SK1[Skip · already known]
    IF1 -- no --> LLM[LLM · Relevance filter]

    LLM --> PR[Code · Parse verdict]
    PR --> IF2{Relevant?}
    IF2 -- no --> SK2[Skip · not pertinent]
    IF2 -- yes --> BP[Code · Build payload]
    BP --> POST[(HTTP POST · Insert)]
```

The LLM is deliberately placed **after** the deduplication check. Postings already stored never reach it — the cheapest call is the one you don't make.

---

## Stack

| Component | Choice | Why |
|---|---|---|
| Orchestration | Dify, self-hosted | Visual workflow with Python nodes: no server, queue or scheduler to write and maintain for what is a linear pipeline ([ADR-001](docs/decisions/001-visual-orchestrator.md)) |
| Relevance filter | Claude Haiku | The task is short, repetitive classification — a small, fast model is the right size, and cost stays negligible ([ADR-004](docs/decisions/004-llm-filter-over-keywords.md)) |
| Data source | JSearch (RapidAPI) | Aggregates Google for Jobs and public boards behind one API; replaced a source that shut down ([ADR-002](docs/decisions/002-data-source-migration.md)) |
| Storage | NocoDB over PostgreSQL | REST API generated on top of a real Postgres database, plus a UI to read results — no backend to write |

---

## Engineering challenges

- **The original data source died mid-project.** The design started on a free RSS feed; it returned 404 by the time it was integrated. Diagnosis and migration to an aggregator API → [ADR-002](docs/decisions/002-data-source-migration.md)
- **One broad query returned zero results.** A single search with many `OR` terms silently collapses to an empty response on Google for Jobs. The fix — three narrow thematic queries — is counter-intuitive and was found empirically → [ADR-003](docs/decisions/003-query-splitting.md)
- **Idempotency across two layers.** A content hash removes duplicates within a run; a pre-insert lookup removes them across runs. Re-running the pipeline inserts nothing new → [Idempotency & deduplication](docs/idempotency-and-deduplication.md)
- **A silent templating failure produced duplicates.** The deduplication lookup was sending a literal `{{offer_id}}` to the database instead of the value — no error, just zero matches and duplicate rows → [Lessons learned](docs/lessons-learned.md)

---

## Configurability

What the monitor follows is defined in two places, both of them content rather than structure:

1. **The three search queries** — the query string of each HTTP node.
2. **The relevance criteria** — a natural-language prompt listing what counts and what to exclude.

Re-pointing the system at a different field (say, data engineering rather than the original domain) means editing three query strings and one prompt. The graph, the deduplication, the storage schema and the idempotency guarantees are unchanged.

Worth being precise about: the queries and the prompt live **inside the workflow nodes**, not in an external config file. This is a parametric design, not a configuration system — a deliberate scope choice for a tool with one user ([ADR-003](docs/decisions/003-query-splitting.md) covers why the queries are shaped the way they are).

---

## Documentation

| Document | Contents |
|---|---|
| [Architecture](docs/architecture.md) | The pipeline, node by node, and why it is shaped this way |
| [Idempotency & deduplication](docs/idempotency-and-deduplication.md) | The two-layer dedup strategy, with code |
| [The LLM relevance filter](docs/llm-relevance-filter.md) | Prompt design, failure modes, and why not keywords |
| [Lessons learned](docs/lessons-learned.md) | What actually took the time |
| [Decision records](docs/decisions/) | Four ADRs on the load-bearing choices |

---

**Gabriele Giudici** — [GitHub](https://github.com/Giudici-Gabriele)

*Last updated: July 2026*

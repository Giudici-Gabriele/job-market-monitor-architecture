# Architecture

The monitor is a single linear pipeline with one fan-out at the top and two early exits inside a loop. It runs on demand; a weekly cron trigger is available but intentionally left off (see [ADR-001](decisions/001-visual-orchestrator.md)).

## Stage 1 — Fetch (fan-out)

Three HTTP nodes run three independent searches against the aggregator API, each with a different thematic query. Every response is handed to its own parser node.

The parser is deliberately total — it never raises, and it drops anything unusable rather than propagating a half-built record:

```python
def main(jsearch_body: str) -> dict:
    import json

    offers = []
    try:
        data = json.loads(jsearch_body)
        jobs = data.get('data', [])
        for job in jobs:
            titolo  = str(job.get('job_title') or '').strip()
            azienda = str(job.get('employer_name') or '').strip()
            sede    = str(job.get('job_city') or job.get('job_state') or '').strip()
            portale = str(job.get('job_publisher') or 'JSearch').strip()
            link    = str(job.get('job_apply_link') or job.get('job_google_link') or '').strip()

            if titolo and link:
                offers.append({
                    "Titolo": titolo,
                    "Azienda": azienda,
                    "Sede": sede,
                    "Portale": portale,
                    "Link": link
                })
    except Exception:
        pass

    return {"offers": offers, "n_jsearch": len(offers)}
```

Three things are load-bearing here:

- **`or ''` rather than a default argument.** The API returns `null` for absent fields, not missing keys. `job.get('employer_name', '')` would happily return `None`.
- **Two fallbacks for the link** (`job_apply_link`, then `job_google_link`). Some publishers only expose one.
- **`if titolo and link`.** A posting with no title cannot be classified, and one with no link cannot be acted on. Both are useless; they are dropped at the boundary rather than stored and filtered later.

Why three queries instead of one — the reason is not obvious — is in [ADR-003](decisions/003-query-splitting.md).

## Stage 2 — Combine and deduplicate

A combine node concatenates the three lists. A second node collapses them on a content hash, since the three searches overlap by design: a posting matching two themes arrives twice.

This is the first of the two deduplication layers; both are covered in [Idempotency & deduplication](idempotency-and-deduplication.md).

## Stage 3 — Per-posting loop

For each unique posting the loop:

1. **Extracts fields** into flat variables.
2. **Checks storage** for the posting's hash — one lookup, `limit=1`.
3. **Exits early if known.** This is the common case on any run after the first, and it is the reason the LLM sits below this branch rather than above it.
4. **Classifies relevance** with the LLM — a single yes/no verdict.
5. **Exits early if not relevant.**
6. **Builds the payload and inserts.**

Both exits are explicit no-op nodes rather than dangling edges: the workflow engine wants every branch to terminate somewhere, and named skip nodes make the run log readable — you can see at a glance how many postings were skipped as known versus rejected as irrelevant.

## Storage schema

One table. The interesting column is the last one.

| Field | Type | Notes |
|---|---|---|
| `Id` | ID | Auto-increment primary key |
| `Titolo` | Text | |
| `Azienda` | Text | |
| `Sede` | Text | |
| `Portale` | Text | The publisher the posting came from |
| `Link` | URL | Direct link to the posting |
| `DataRilevamento` | DateTime | When the monitor first saw it |
| `OffertaId` | Text | Content hash — the deduplication key |

`OffertaId` is a *derived* key, not the aggregator's identifier. That choice is deliberate and is explained in [Idempotency & deduplication](idempotency-and-deduplication.md).

## What the loop returns

Nothing meaningful, and that is by design: the pipeline's product is the side effect — rows written to storage. The loop's output variable is wired to a value that exists on every branch, so the engine's requirement for a defined output is satisfied without inventing a synthetic result nobody reads.

---

[← Back to README](../README.md)

# ADR-003 — Split one broad query into three narrow thematic queries

**Status:** Accepted · June 2026

## Context

The monitor needed to cover several related areas. The natural expression is one query with the terms in `OR` — one request, one response, one parser, minimum quota.

That query returned `data: []`. **Not an error. Not a rate limit. An empty list, HTTP 200.**

The same query with fewer terms returned results. So did each term alone. The failure was not in any term; it was in their number.

## Investigation

Shortening progressively established the boundary. Google for Jobs is a search engine, not a database: a long disjunction is not evaluated as "any of these" but interpreted as a single intent, and past a certain length it matches nothing rather than degrading gracefully.

A second finding came out of the same testing, and it is the sharper one: **queries built from domain vocabulary collapse to zero even when short.** Precise professional terms — the ones practitioners actually use — return nothing, because they are not the words that appear in job *titles*. The index is built from how postings are written, not how the field is spoken about.

## Options considered

**Keep one query, drop terms.** Fits the quota, silently loses coverage on whatever gets dropped.

**One query per term.** Maximum coverage, maximum quota consumption, heavy overlap between results.

**Group terms into a few thematic queries.** Each stays short enough to survive; each is expressed in title vocabulary; overlap is bounded and can be deduplicated.

## Decision

**Three thematic queries**, one per coherent area, each verified by `curl` to return a non-empty result before being wired in.

Three is not a principled number — it is the smallest grouping that covered the areas with every query returning results. It is a property of the search engine, discovered empirically, not a design goal.

Each query is phrased in **the vocabulary of job titles**, not of the domain. This is the durable part of the decision: writing queries in the language of the *postings* rather than the language of the *field*.

## Consequences

**Accepted:**
- Three requests per page instead of one — nine per run at three pages, comfortably inside the quota ([ADR-002](002-data-source-migration.md)).
- The three result sets overlap: one posting matching two themes arrives twice. Handled by the in-memory hash dedup ([Idempotency & deduplication](../idempotency-and-deduplication.md)) — this ADR is *why* that layer exists.
- Adding a theme means adding a branch (HTTP node + parser), not editing a string. Three parallel branches is the practical ceiling before the graph wants a loop over a query list.
- **Every query must be verified before it is trusted.** A query that silently returns nothing looks exactly like a query with no matches.

**Gained:**
- Coverage that a single query cannot achieve at any length.
- Fan-out shape: a query returning nothing degrades that theme, not the run.

## Lesson

**The failure was silent and looked like a valid result.** `data: []` from a search API reads as "nothing matched" — a fact about the world, not a bug. It was a fact about query length. An empty response from a search engine deserves suspicion, not acceptance, and the way to earn confidence is `curl` before wiring.

This generalises past this API: **an empty result and a broken request are the same HTTP 200.**

---

[← Back to README](../../README.md)

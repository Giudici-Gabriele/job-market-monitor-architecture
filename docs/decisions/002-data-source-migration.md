# ADR-002 — Replace the dead RSS source with an aggregator API

**Status:** Accepted · June 2026 · supersedes the original data source

## Context

The system was designed around a major job board's public RSS feed: free, no key, no quota, no terms to accept. The plan was written against it.

When integration began, the feed returned **HTTP 404**. Not a transient error — the endpoint was gone. The board's `/jobs` path returned **403** to programmatic requests, which is the same message stated differently: *scraping is not welcome here.*

The feed had been quietly discontinued. Nothing announced it; the plan simply described a resource that no longer existed.

## Options considered

**Scrape the board directly.** The 403 is a deliberate signal. Working around it means fighting bot detection permanently, against a company with more resources than this project has, while violating terms of service. Any success is temporary. Rejected on both durability and legitimacy.

**Query several job boards' individual APIs.** Most require a partner agreement. Those that don't cover a slice of the market each, so this means N integrations, N schemas, N failure modes — for a tool with one user.

**An aggregator API.** [JSearch](https://rapidapi.com/letscrape-6bRBa3QguO5/api/jsearch) sits on Google for Jobs plus public boards: one integration, one schema, coverage across boards including the one that had just closed. Costs: a paid dependency with a quota, an intermediary who could himself disappear, and no control over ranking.

## Decision

The aggregator, on the free tier — 200 requests/month.

The quota decided it. Consumption is roughly **nine requests per run** (three queries × three pages). Even weekly, that is ~40/month against a 200 cap: the free tier is not a trial to grow out of, it is permanently sufficient at this workload. A paid dependency whose price is zero at the scale in question is not really a paid dependency.

Coverage clinched it: routing through Google for Jobs reaches the original board's postings anyway — the ones that had just become unreachable directly.

## Consequences

**Accepted:**
- A third-party intermediary is now a hard dependency. This ADR exists partly because that risk just materialised once, on a source that looked *more* stable than this one.
- The quota is a real ceiling. Nine requests per run is fine; per-company query expansion would need arithmetic first.
- No control over ranking or coverage. What the aggregator doesn't index, the monitor doesn't see.
- Aggregation across publishers means the same job arrives under different upstream IDs — which is precisely why deduplication uses a derived content hash. See [Idempotency & deduplication](../idempotency-and-deduplication.md).

**Gained:**
- Broader coverage than the original single-board feed.
- One schema, one failure mode, one integration.

## Lesson

**A free, unofficial, undocumented endpoint is not infrastructure** — it is something that works until it doesn't, with no announcement and no migration path. The original plan treated the feed as a given because it was free and had always worked. Its replacement is a service with terms, a quota and a business reason to keep existing, which is a weaker-sounding guarantee and a much stronger one.

The verification cost was ten minutes with `curl`. It should have happened while the plan was being written, not while it was being executed.

---

[← Back to README](../../README.md)

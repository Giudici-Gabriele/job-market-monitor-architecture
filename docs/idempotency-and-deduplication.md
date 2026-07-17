# Idempotency & deduplication

**The requirement:** the pipeline can be run at any time, as often as you like, and must never store the same posting twice. Nothing about the trigger should need to be careful.

This is the property that makes the monitor usable. Without it, every manual run would pollute the table and re-reading results would mean sorting duplicates by hand — which is exactly the chore the system exists to remove.

Two layers, because there are two distinct sources of duplication.

## Layer 1 — Within a run: a content hash

The three searches overlap on purpose: a posting that matches two themes comes back twice in the same run. Storage has not been touched yet, so this must be resolved in memory.

```python
def main(jsearch_offers: list) -> dict:
    import hashlib

    seen = set()
    unique_offers = []

    for offer in (jsearch_offers or []):
        titolo = str(offer.get("Titolo") or "").lower().strip()
        azienda = str(offer.get("Azienda") or "").lower().strip()
        oid = hashlib.md5(f"{titolo}|{azienda}".encode()).hexdigest()[:16]
        if oid not in seen:
            seen.add(oid)
            offer["OffertaId"] = oid
            unique_offers.append(offer)

    return {"all_offers": unique_offers, "n_total": len(unique_offers)}
```

### Why a derived hash instead of the API's own ID

The aggregator supplies a job ID. Using it would have been the obvious move, and it is wrong here: **the same posting reached through two different publishers carries two different IDs.** The aggregator sits on top of many boards; the same job, syndicated to two of them, is two records upstream and one job in reality. An upstream ID deduplicates the *source's* records. A hash of title + company deduplicates the *job*, which is the thing being tracked.

### Why `title|company`

It is the smallest pair that identifies a posting in practice. Location is unstable ("Milan", "Milano", "Lombardy", empty). Publisher is exactly what we are trying to see past. Description text is reworded per board.

The tradeoff is explicit and accepted: a company posting two genuinely different roles with an identical title collapses into one. For a monitor whose job is to surface *things worth a look*, a false merge is cheaper than a duplicate — and in practice identical titles from one company are usually the same role reposted.

### Details worth noting

- **`.lower().strip()` before hashing.** `"Data Engineer"` and `"data engineer "` are the same job. Normalise before hashing or the hash is decorative.
- **The separator `|`.** Without it, `("ab", "c")` and `("a", "bc")` hash identically. It costs one character.
- **Truncation to 16 hex chars.** 64 bits. Collision risk at this scale is nil, and the key stays readable in the UI.
- **`(jsearch_offers or [])`.** An empty upstream response yields `None`, not `[]`.

## Layer 2 — Across runs: a pre-insert lookup

The hash is stored alongside each row. Before inserting, the loop asks storage whether that hash already exists:

```
GET <table>?where=(OffertaId,eq,<hash>)&limit=1
```

```python
def main(dedup_response: str) -> dict:
    import json
    try:
        data = json.loads(dedup_response)
        total = data.get("pageInfo", {}).get("totalRows", 0)
        return {"exists": total > 0}
    except Exception:
        return {"exists": False}
```

Note the failure mode: on a malformed response the node returns `False` — "not a duplicate". This is the deliberate choice of the two evils. Returning `True` on a parse error would make the pipeline **silently skip** postings whenever storage hiccuped, and silent data loss is invisible. A spurious duplicate row is visible and harmless. **Fail toward the mistake you can see.**

## Why not a unique constraint

Postgres is underneath; a unique index on `OffertaId` would enforce this at the database. It was not used, for a reason specific to the setup: the insert goes through a generated REST API, and a constraint violation would surface as an HTTP error inside a loop iteration. Rather than teach the workflow to distinguish "expected duplicate" from "real failure" by parsing error bodies, the check is an explicit step and a duplicate is simply never sent.

A unique index would still be worth adding as a backstop. It is not there today.

## Verification

Idempotency was tested the only way that means anything: run the pipeline, record the row count, run it again unchanged, compare.

- Run 1 → rows written.
- Run 2, no changes → **row count unchanged, zero duplicates.**

The result matters more than the scale it was measured at: the second run produced no new rows, which is the property being claimed.

---

[← Back to README](../README.md)

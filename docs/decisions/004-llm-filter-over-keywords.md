# ADR-004 — Filter relevance with an LLM rather than keyword rules

**Status:** Accepted · June 2026

## Context

The searches are deliberately broad ([ADR-003](003-query-splitting.md)), so they return postings that match the words and miss the point. Something has to reject them before they reach storage, or the table becomes the noise it was meant to replace.

## The distinction that has to be made

The build needed to separate:

- *Financial advisory to companies* — relevant.
- *Financial advisory to private individuals* — irrelevant.

Same words. Opposite verdicts.

This is not an edge case, it is the **typical** case. Every field has role pairs that are lexically adjacent and practically unrelated. A monitor that cannot separate them is a keyword alert with extra steps.

## Options considered

**Keyword include/exclude lists.** Free, instant, deterministic, debuggable. And structurally unable to make the distinction above: the discriminating words appear in both. A blocklist on *private* would reject genuine postings mentioning private equity. There is no tuning that fixes this — the signal is in the meaning, not the tokens.

**A trained classifier.** Correct in principle, and it needs a labelled dataset that does not exist. Bootstrapping it would mean months of manual labelling for a personal monitor. Wrong tool at this scale.

**An LLM as judge.** Handles the distinction natively, takes criteria in plain language, needs no training data. Costs: a per-posting API call, non-determinism, a new failure mode (misclassification), and criteria that live in a prompt rather than in code.

## Decision

An LLM, **Claude Haiku**, one yes/no verdict per posting from title and company.

Model size follows the task: this is short, repetitive classification, not reasoning or generation. The smallest fast model is the right one and cost stays negligible — a larger model would buy nothing measurable here.

Two structural choices matter as much as the model:

**The filter sits after the storage dedup check**, so postings already known are never sent to it. After the first run, most postings on any run are already known — this is a large saving for one edge in the graph.

**The criteria are two natural-language lists**, includes and excludes. The exclude list does most of the work; see [The LLM relevance filter](../llm-relevance-filter.md).

## Consequences

**Accepted:**
- Non-deterministic. The same posting could in principle be judged differently on two runs — mitigated in practice because each posting is judged exactly once, then stored.
- Misclassification is possible in both directions. A false negative is invisible: the posting is skipped and never appears. This is the real risk and it is not currently measured.
- A hard dependency on an LLM provider for the core function.
- **The verdict must be parsed**, and parsing introduced its own silent failure — an accented reply defeated a `startswith` check and rejected everything. See [the filter doc](../llm-relevance-filter.md).

**Gained:**
- The distinction that motivated the project, made correctly.
- Criteria that are editable in plain language: re-pointing the monitor at another field is a prompt edit, not a rules rewrite.
- No training data, no labelling, no model to maintain.

## Lesson

**Use the model for the judgement, not for the plumbing.** The LLM is one node, doing the single thing that has no deterministic implementation. Fetching, hashing, deduplication and storage are ordinary code, because they have ordinary solutions that are cheaper, faster and testable.

The temptation with a capable model is to hand it the whole task. The value here came from handing it the smallest part of the task that was genuinely hard.

---

[← Back to README](../../README.md)

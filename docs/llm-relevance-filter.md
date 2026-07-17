# The LLM relevance filter

This is the component that justifies the project. Everything else — fetching, hashing, storing — is plumbing that a cron job and forty lines of Python could do. The filter is the part that could not be built any other way until recently.

## Why keywords fail

The searches are broad on purpose: a narrow search misses postings whose title uses a word you didn't think of. Broad searches return a lot of noise, so something must reject the noise.

Keyword matching cannot do it, and the reason is structural rather than a matter of tuning. The postings that need rejecting **contain the right words**. Consider the distinction this build needed:

- *Financial advisory to companies* — relevant.
- *Financial advisory to private individuals* — irrelevant.

Same vocabulary. Opposite verdicts. No stopword list, regex, or scoring threshold separates them, because the difference is not in which words appear but in what the sentence means. A blocklist on "private" would discard genuine postings that merely mention private equity.

This generalises past the field I built it for. Every domain has these pairs — roles that are lexically adjacent and practically unrelated. Separating them is a judgement, and judgement is what the model is for.

## The prompt shape

The prompt gives the model a posting's title and company and asks for a single verdict. Its body is two lists:

```
Relevant categories:
  1. [role or area of interest]
  2. [role or area of interest]
  ...

Explicitly exclude:
  - [adjacent roles that must not pass]
  ...

Answer with YES or NO only.
```

**The exclusion list is the half that does the work.** A first version listing only what to include let through a steady drip of near-misses — postings that plausibly touched the target area without being it. Naming the near-misses explicitly is what made the filter sharp. When the filter is wrong, the fix is almost always a new line under *exclude*, not a rewrite.

Concretely, the exclusions carry the "to companies, not to individuals" distinction and reject generic staffing roles that happen to share a job title with the real target. That single list is the difference between a useful table and a noisy one.

## Configuring it for a different field

These two lists **are** the domain. To follow data engineering roles instead of the field I pointed it at, the prompt becomes:

```
Relevant categories:
  1. Data engineering — pipelines, ETL, warehousing
  2. Analytics engineering

Explicitly exclude:
  - Data entry and data operations roles
  - Business analyst roles with no engineering component

Answer with YES or NO only.
```

Nothing else in the system changes: same graph, same deduplication, same schema. Pair this with the three query strings ([ADR-003](decisions/003-query-splitting.md)) and the monitor is pointed somewhere new.

## Two failure modes worth recording

**The model answered in the local language, with an accent.** The verdict parser tested `startswith("SI")`. The model, prompted in Italian, replied `Sì` — accented. The comparison failed, and *every* posting was silently classified as not relevant. The pipeline ran clean and stored nothing.

The parser now normalises the accent before comparing. The general lesson is the one worth keeping: **a verdict parser that only recognises the positive answer fails toward silence.** A "no" and an unparseable response are indistinguishable, so a formatting mismatch looks exactly like a working filter with nothing to report. Parse both branches explicitly, or log the raw response.

**Variables typed by hand are not interpolated.** In the LLM node, writing `{{titolo}}` in the prompt sends the model the literal string `{{titolo}}` — it has to be inserted as a variable reference through the editor's picker. The model was being asked to classify a placeholder. Covered with its siblings in [Lessons learned](lessons-learned.md).

Both bugs share a shape: the pipeline succeeded, every node was green, and the output was wrong. That is the characteristic failure of a system whose steps cannot fail loudly — and the reason the run log now surfaces skip counts by *reason* rather than a single total.

## Model choice

Claude Haiku. The task is a yes/no classification on two short strings, repeated per posting — the smallest, fastest model that does it well is the correct one, and cost stays negligible. Reasoning in [ADR-004](decisions/004-llm-filter-over-keywords.md).

The filter is also placed **after** the storage check, so postings already known are never sent to the model. Most postings on any given run are already known.

---

[← Back to README](../README.md)

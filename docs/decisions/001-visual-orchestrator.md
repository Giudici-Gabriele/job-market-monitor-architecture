# ADR-001 — Run on a visual orchestrator rather than a standalone script

**Status:** Accepted · June 2026

## Context

The pipeline is linear: fetch, deduplicate, classify, store. Perhaps two hundred lines of Python. It needs to run on a schedule or on demand, call an HTTP API, call an LLM, and write to a database.

A self-hosted [Dify](https://dify.ai) instance was already running and maintained for other projects of mine. That is a real input to this decision, not an afterthought.

## Options considered

**A Python script on cron.** Fewer moving parts, everything in version control, testable with ordinary tools. Costs: somewhere to run it, dependency and secret management, a logging story, and — the real one — no visibility into a *failed run* without going to read files on a server.

**A visual workflow orchestrator.** Per-node execution logs with inputs and outputs, retries and HTTP handling built in, LLM nodes with managed credentials, scheduling included. Costs: the logic lives in a GUI, so it is not in git, not unit-testable, and not reviewable as a diff.

## Decision

The orchestrator, on the strength of two things.

**The run log.** This pipeline's characteristic failure is silent and mid-graph — a parse returning empty, a filter rejecting everything (both happened; see [Lessons learned](../lessons-learned.md)). Being able to open a run and read what each node received and emitted is the single most valuable debugging affordance for this shape of problem, and it is exactly what a script does not give you for free.

**The marginal cost was near zero.** The instance existed. A script would have meant standing up and owning new infrastructure for a tool with one user.

## Consequences

**Accepted:**
- The logic is not in git. This repository is the mitigation, and a partial one: it documents the design, not the graph.
- No unit tests. The Python nodes are pure functions and would be trivially testable in isolation — the platform provides nowhere to run them.
- Vendor lock-in on the graph structure. The Python inside the nodes is portable; the wiring is not.
- Editing is manual and click-based, which caused a class of bug of its own — see [Lessons learned](../lessons-learned.md).

**Gained:**
- Per-node run logs, which is how every bug in this project was actually found.
- No infrastructure, secrets management, or deployment story to own.

**Revisit if:** the graph outgrows what fits on a screen, or a second deployment is needed. Either would tip the balance toward code, and the node bodies would port largely as-is.

## Note on scheduling

A weekly cron trigger is configured but **left off**; runs are manual. With one user and a source that changes slowly, an unattended weekly run buys nothing and quietly consumes the API quota. It is one switch away when it is worth it.

---

[← Back to README](../../README.md)

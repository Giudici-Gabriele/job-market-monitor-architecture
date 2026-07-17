# Lessons learned

The architecture took an afternoon. These took the rest of the time. They are recorded because they are the honest answer to "what was hard about this", and because every one of them shares a shape: **the pipeline reported success and the output was wrong.**

## The templating failure that produced duplicates

The deduplication lookup filters storage by hash:

```
where=(OffertaId,eq,{{offer_id}})
```

Typed by hand into the HTTP node's query parameter, `{{offer_id}}` is sent **literally**. The variable has to be inserted as a reference through the editor's picker, which produces a fully-qualified node reference rather than the bare name.

The consequences, in order: storage was asked for rows whose hash equals the string `{{offer_id}}` → zero matches → every posting looked new → the LLM classified postings already stored → duplicates. No error at any step. Every node green.

Diagnosis came from reading the run log for a posting that was *known* to be in the table and finding `totalRows: 0` in the lookup response. The same failure existed in the LLM node's prompt (see [the filter doc](llm-relevance-filter.md)).

**The lesson:** in a visual orchestrator, a variable reference and a string that looks like one are indistinguishable on screen and behave completely differently. When a step's *contract* is "find the row", assert against a case you know the answer to before trusting it.

## Duplicating nodes carries hidden state

The Python nodes in this Dify instance have an editor bug when created fresh from the menu; the working practice is to duplicate an existing node. That workaround has its own cost: **a duplicated node inherits the source node's function signature, declared inputs and declared outputs.**

Five separate errors in the first end-to-end run traced back to this — a node duplicated from a neighbour, its body rewritten, its *declarations* still describing the neighbour. Each looked like a different bug and had one cause.

Now the checklist after any duplication is: rewrite the body, realign `def main(...)`, realign the input variables, realign the output variables. In that order, every time.

## Output variable names must match the returned dict exactly

A node declaring output `nocodb_payload` while returning `{"nocodb_payload_": ...}` fails with "output is missing". Obvious once seen, invisible while reading code that looks correct — the trailing underscore was a typo in the *declaration*, not the code, so the Python read fine.

## Don't paste prose into a code editor

Copying a snippet along with its surrounding descriptive line (`Input: ... ← ...`) into the Python editor is a `SyntaxError`. Related: `def` must sit at column 0. Both cost more time than they should have, both times while moving code from notes into the editor.

## Verify assumptions about the platform, not the docs

The implementation plan assumed the workflow engine offered no Boolean type for code node outputs and specified integer flags with `== 1` comparisons throughout. The instance **does** support Boolean natively.

The plan was written against what the platform was believed to do. Ten minutes in the UI would have replaced the assumption with a fact and simplified every conditional in the graph. The branches now use native Booleans and read as `is true`.

## The meta-lesson

Four of the five bugs above were **silent**. The workflow completed, the log was green, and the table was wrong — empty, or full of duplicates, or missing everything. A pipeline of steps that cannot fail loudly will fail quietly instead, and quiet failure in a system you run weekly can persist for weeks.

The counter-measures that survived: assert against a case whose answer you already know, log skips **by reason** rather than as a total, and parse both branches of a verdict rather than only the one you're looking for.

---

[← Back to README](../README.md)

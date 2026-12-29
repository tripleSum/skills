---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it, its parent issue/spec (if any), and any linked prototype source files from the issue tracker / workspace and state its title before starting. If the reference is ambiguous, ask.

Pin `BASE_SHA=$(git rev-parse HEAD)`. Before you change behaviour, call the Skill tool with "tdd".

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, commit your work to the current branch.

Then call the Skill tool with "code-review" against `BASE_SHA` to launch 1 independent reviewer in Rex (`rexume task start --float --interactive`, defaulting to `agy` Carbon High unless specified), with its report returned directly to you:

- **`PASS`**: release the reviewer (`rexume task release`) and report done (including any major deviations from the spec's Implementation Decisions).
- **`FAIL` (round 1 or 2)**: fix every listed issue, re-run checks, commit on top, and resume the **same** reviewer (`rexume task send` / `--resume`) on the incremental diff against `BASE_SHA`. You must obtain an explicit `PASS` before reporting done.
- **Still `FAIL` after round 3**: release the reviewer, ensure the current branch compiles and passes tests, and stop — report the unresolved items (and any major deviations from the spec's Implementation Decisions) back to the coordinator (or user) so it can record `[!]` and continue.

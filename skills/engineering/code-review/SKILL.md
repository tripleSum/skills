---
name: code-review
description: "Review the changes since a fixed point (commit, branch, tag, or merge-base) across two independent columns — Spec & Prototype and Standards & Bug — in a single independent reviewer agent (defaulting to agy Carbon High via Rexume), returning an explicit PASS or FAIL. Use when the user wants to review a branch, a PR, work-in-progress changes, or asks to \"review since X\"."
---

Two-column review of the changes since a fixed point the user supplies:

- **Spec & Prototype**: does the code faithfully implement the ticket, parent spec, and prototype across every entry point?
- **Standards & Bug**: does the code conform to this repo's documented coding standards, stay free of real bugs, and pass tests?

A **single independent reviewer agent** (model chosen by user input; defaults to `agy` Carbon High) audits both columns independently and returns directly to the caller. Overall verdict is `PASS` only when **both** columns `PASS`.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

## Process

### 1. Pin the fixed point

Whatever the user said is the fixed point (a commit SHA, branch name, tag, `main`, `HEAD~5`, etc.). If they didn't specify one, ask for it.

The diff is `git diff --merge-base <fixed-point>` plus the untracked files (`git ls-files --others --exclude-standard`). List the commits with `git log <fixed-point>..HEAD --oneline`.

Before going further, confirm the fixed point resolves (`git rev-parse <fixed-point>`) and the diff is non-empty. A bad ref or empty diff should fail here, not inside the reviewer agent.

### 2. Identify the spec source

Look for the originating spec, in this order:

1. Issue references in the commit messages (`#123`, `Closes #45`, GitLab `!67`, etc.), fetched via the workflow in the tracker doc.
2. A path the user passed as an argument.
3. A spec file under `docs/`, `specs/`, or `.scratch/` matching the branch name or feature.
4. If nothing is found, ask the user where the spec is. If they say there isn't one, skip the **Spec & Prototype** column and note "no spec available".

Also resolve any **parent issue/spec** and **prototype source path** linked from the ticket or parent spec (plus any explicit clauses where the written spec overrides the prototype).

### 3. Identify the standards sources

Search the repo for every file that documents how code should be written (`AGENTS.md`, `CODING_STANDARDS.md`, `CONTRIBUTING.md`, `GLOSSARY.md`, and relevant ADRs under `docs/adr/` must be included when present).

On top of whatever the repo documents, the Standards axis always carries the **smell baseline** below: a fixed set of Fowler code smells (_Refactoring_, ch.3) that applies even when a repo documents nothing. Two rules bind it:

- **The repo overrides.** A documented repo standard always wins; where it endorses something the baseline would flag, suppress the smell.
- **Always a judgement call.** Each smell is a labelled heuristic ("possible Feature Envy"), never a hard violation. Like any standard here, skip anything tooling already enforces.

Each smell reads *what it is* → *how to fix*; match it against the diff:

- **Mysterious Name**: a function, variable, or type whose name doesn't reveal what it does or holds. → rename it; if no honest name comes, the design's murky.
- **Duplicated Code**: the same logic shape appears in more than one hunk or file in the change. → extract the shared shape, call it from both.
- **Feature Envy**: a method that reaches into another object's data more than its own. → move the method onto the data it envies.
- **Data Clumps**: the same few fields or params keep travelling together (a type wanting to be born). → bundle them into one type, pass that.
- **Primitive Obsession**: a primitive or string standing in for a domain concept that deserves its own type. → give the concept its own small type.
- **Repeated Switches**: the same `switch`/`if`-cascade on the same type recurs across the change. → replace with polymorphism, or one map both sites share.
- **Shotgun Surgery**: one logical change forces scattered edits across many files in the diff. → gather what changes together into one module.
- **Divergent Change**: one file or module is edited for several unrelated reasons. → split so each module changes for one reason.
- **Speculative Generality**: abstraction, parameters, or hooks added for needs the spec doesn't have. → delete it; inline back until a real need shows.
- **Message Chains**: long `a.b().c().d()` navigation the caller shouldn't depend on. → hide the walk behind one method on the first object.
- **Middle Man**: a class or function that mostly just delegates onward. → cut it, call the real target direct.
- **Refused Bequest**: a subclass or implementer that ignores or overrides most of what it inherits. → drop the inheritance, use composition.

### 4. Launch the independent reviewer

Load `rexume` and `rex` if not already loaded. Choose the reviewer runtime/model from the user's input (defaulting to `agy --model gemini-4-carbon-high -i '<prompt>'`), and pass its permission-bypass flag (`--dangerously-skip-permissions` for `agy` & `claude`, `--dangerously-bypass-approvals-and-sandbox` for `codex`).

Launch **one** fresh reviewer in Rex via `rexume task start --key review-<ref> --title 'Review · <ref>' --float --interactive -- <command>` and collect its report with `rexume task wait <id>`. If a completed turn is only waiting on a background command, advance with `rexume task next <id>` and `rexume task wait <id>` until the report arrives (do **not** poll `task show` / `rex capture` or poke the reviewer with `task send`; interim turns are not rework rounds). On follow-up rework rounds, resume this **same** reviewer (`rexume task send <id>` / `--resume`) with the incremental diff (`<prev-sha>..HEAD`) alongside the cumulative `<fixed-point>` baseline.

**Reviewer prompt** must state that this is a read-only review (do not modify repo files, git state, or issues), include the diff commands and commit list, the ticket + parent spec + prototype source paths (and any explicit spec-over-prototype overrides), the standards files from step 3, and **the smell baseline from step 3 pasted in full**, and require two independent columns plus an explicit overall verdict:

- **`## Spec & Prototype`**: read the ticket, parent issue/spec, and prototype source files directly. Report missing, partial, or wrong requirements, prototype drift, partial entry-point rollouts (e.g. updating one view while leaving a sibling surface stale), and scope creep — quoting the spec/prototype for each. Prototype drift and missed entry points are hard failures unless explicitly overridden by the spec. When UI or client-side behaviour changes, verify all affected entry points yourself in a headless browser (following the repo's browser-testing rules) and run the repo's performance gate when configured. End with `Column Verdict: PASS` or `Column Verdict: FAIL`.
- **`## Standards & Bug`**: check the diff against the repo's standards files (from step 3) and the smell baseline; hunt real bugs; and re-run affected tests and `typecheck` yourself. Distinguish hard violations and real bugs (which fail the column) from baseline smell judgement calls, and skip anything tooling already enforces. End with `Column Verdict: PASS` or `Column Verdict: FAIL`.
- **`## Overall Verdict`**: end the report with an explicit `PASS` (only if **both** columns passed) or `FAIL` followed by a numbered must-fix list citing exact file, line, and rule/spec reference.

### 5. Report

Present the reviewer's `## Spec & Prototype`, `## Standards & Bug`, and `## Overall Verdict` (`PASS` or `FAIL` + must-fix list) without merging the two columns (see _Why two axes_).

## Why two axes

A change can pass one axis and fail the other:

- Code that follows every standard but implements the wrong thing → **Standards pass, Spec fail.**
- Code that does exactly what the issue asked but breaks the project's conventions → **Spec pass, Standards fail.**

Reporting them separately stops one axis from masking the other.

---
name: implement-spec
description: "Implement the result of /to-spec and /to-tickets in code."
disable-model-invocation: true
---

You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

The goal is the entire spec implemented on the **current branch**, strictly **one ticket at a time** in blocking-dependency order (complete one before starting the next; no parallel worktrees), with every ticket resolved the way the issue tracker closes work.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed.

Topology: `Coordinator (implement-spec) → Worker (implement) ⇄ 1 Reviewer (code-review)`.

Delegate all hands-on work to a fresh **worker agent** per ticket via `rexume` (load `rexume` and `rex` first).

Communication to and from workers should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, prototype path, research notes, previous commits, and any reviewer model preference the user specified. Don't duplicate information already available via pointers.

Stay strictly in the coordinator role: dispatch tickets, wait for the worker's final outcome, close or mark tickets, and report the final summary. Do **not** launch reviewers, read review reports, drive a browser, run routine tests, or relay messages between worker and reviewer.

## Steps

1. Read the spec and tickets to understand the task graph.

2. (optional) Use an **exploration subagent** to conduct any exploration required by the tickets - relevant codebase files or external documentation. Ensure the exploration subagent can save files - it should save its markdown notes in a directory outside the repo, accessible by all future workers.

3. If the issue tracker closes work through PRs, or the user asks for one, open a draft PR after the first ticket completes in step 5, marked as closing the spec and tickets.

4. Pick the next unblocked ticket and launch a fresh **worker agent** with:

   ```sh
   rexume task start --key ticket-<id> --title 'Opus · <id>' --split auto --interactive -- claude --dangerously-skip-permissions --model opus -n 'Opus · <id>' '<brief>'
   ```

   Swap the command after `--` (and the title) only when the user specifies another worker/model, passing its permission-bypass flag (`--dangerously-skip-permissions` for `agy` & `claude`, `--dangerously-bypass-approvals-and-sandbox` for `codex`). In `<brief>`, pass context pointers to the ticket, parent spec, any linked prototype, and any user-requested reviewer model, and tell the worker to run `implement` end-to-end (including its `code-review` loop) on the current branch and report `PASS` or its round-3 unresolved blockers, along with any major deviations from the spec's Implementation Decisions (what changed and why).

5. Wait for the worker (`rexume task wait <id>`), handle the outcome, and release the worker (`rexume task release <id>`) before starting the next ticket:
   - **`PASS`**: resolve/close the ticket the way the issue tracker closes work.
   - **Unresolved after 3 review rounds**: as long as the current branch builds and tests green, mark `[!]` with the unresolved items recorded on the ticket/summary and continue directly to the next ticket. Pause only when a broken build or red test suite blocks subsequent tickets.

6. Repeat steps 4–5 one ticket at a time as completed tickets unlock the frontier.

7. Once all tickets are complete, if a draft PR exists, rewrite its body (keeping the closing references) and mark it ready for review. Report a concise summary of completed tickets, any `[!]` items, and any major deviations from the spec's Implementation Decisions (which ticket, what changed, and why).

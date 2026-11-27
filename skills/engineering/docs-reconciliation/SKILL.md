---
name: docs-reconciliation
description: >
  Use when wrapping up any medium-or-larger change — implemented a spec or plan;
  added, renamed or removed a table, column, endpoint, function, queue, cron, env
  var, seed or enum value; changed a pipeline flow, lifecycle or contract — BEFORE
  declaring the task done or committing. Forces reconciling every README, CLAUDE.md,
  spec and skill that describes the touched area with the new reality, and reporting
  per doc what was updated or why no change was needed.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <changed-area-or-file>
---

# Docs Reconciliation

A medium-or-larger change makes the docs that describe it **wrong**, not just incomplete.
Stale docs are worse than no docs: the next engineer or agent trusts them and builds on
a false picture.

**A change is not done until the docs that describe it match reality — or you have
stated explicitly that they already do.** Reconciling docs is a completion step on the
same tier as tests passing, not an afterthought at the bottom of a checklist.

## When to use

Run the recipe when your change does ANY of:

- Implements or advances a spec, plan or ADR.
- Adds, renames or drops a **table, column, key, index**, or changes a relationship.
- Adds or changes a **service, function, queue, topic, schedule, storage trigger, env var, IAM role or config parameter**.
- Adds a **seed, enum value, status, rule set, product type or adapter**.
- Changes a **pipeline flow, lifecycle, state transition, calculation, API or stored-procedure contract**.
- Adds or removes a **local run command, script or run mode**.

**Skip only when** nothing a doc covers changed: a behavior-preserving bug fix, a pure
internal rename, a typo, a comment, a test-only tweak. When skipping, say so in one line
("Docs checked — no doc describes this behavior"), never silently.

## The recipe (all four steps, in order)

### 1. Locate every doc that describes the touched area

| Doc | Why it drifts |
|---|---|
| `README.md` of each service/package you touched | Structure tree, env vars, run commands |
| Root `README.md` / `CLAUDE.md` / `AGENTS.md` | Architecture overview, layout, commands |
| Matching spec / plan / ADR | Status, decisions superseded during implementation |
| Runbooks and operational docs | Steps that reference renamed resources |
| API docs (OpenAPI, Swagger annotations) | Fields, status codes, examples |
| Agent skills whose description covers the area | Patterns and file paths agents will follow |
| Diagrams (Mermaid, images with source) | Flows and data models — drift fastest |

Search, do not guess: `grep -rn "<old_name>" --include=*.md .` for every renamed or
removed identifier.

### 2. Diff described reality against the change, section by section

Walk each doc: structure tree, data-model table, env-var table, flow diagram, seeds
list, triggers, run commands, examples. Write down every line that is now **false**
and every thing that is now **missing**.

### 3. Fix the stale parts

- Update prose, tables and diagrams to describe what the code **now** does.
- **Delete** descriptions of removed things — a doc describing a dropped table misleads as much as one missing the new table.
- Add the new tables, flows, variables and commands.
- Mark the spec/plan status (`Implemented`, `Superseded by …`). A spec is the plan; the README is the current state — both must be true.

### 4. Report what you did

In the final summary, one line per doc:

```
Docs:
- services/orders/README.md — updated env-var table (+ORDERS_QUEUE_URL), flow diagram
- CLAUDE.md — updated "Pipeline" section; removed legacy importer
- docs/specs/2026-03-02-order-inbox-design.md — status → Implemented
- docs/runbooks/replay.md — checked, no change needed (does not reference the inbox)
```

No silent skips — the reviewer must be able to challenge a "no change needed" call.

## Rationalization table

| Excuse | Reality |
|---|---|
| "Docs are a nice-to-have" | A stale README actively misleads. It is a correctness step. |
| "I'll add a TODO" | You have the context now; the next person will not. |
| "The spec already covers it" | The spec is the plan; the README is the operating manual. Both drift. |
| "Only a small part changed" | Then the doc edit is small — two minutes, not a reason to skip. |
| "Nobody reads that README" | Agents read it first, every session. |
| "The code is self-documenting" | Readers grep the docs before they read your diff. |
| "I don't know which doc" | Step 1 tells you: each touched service's README, root docs, the matching spec. |

## Common mistakes

- **Updating the spec but not the service README** — the design and the manual drift independently.
- **Fixing prose but leaving the diagram or table wrong** — ASCII flows, data-model tables and env-var tables go stale first; diff them explicitly.
- **Adding the new thing without deleting the removed thing.**
- **Renaming in code but not in runbooks** — the on-call engineer runs the old command at 3 a.m.
- **Silently deciding "no update needed"** — say it out loud so a reviewer can catch a bad call.

## Red flags — run the recipe now

- "Tests pass, so I'm done."
- "I'll update the docs in a follow-up."
- "The requester only asked me to implement the spec."
- Docs reconciliation sitting as the last, optional item of your checklist.

## Checklist

- [ ] Searched docs for every renamed or removed identifier
- [ ] Every touched service's README reconciled (tree, env vars, commands, flows)
- [ ] Root docs / agent instructions reconciled
- [ ] Spec / plan / ADR status updated
- [ ] Diagrams and tables diffed, not just prose
- [ ] Removed things deleted from docs
- [ ] Final report lists each doc as "updated …" or "checked — no change because …"

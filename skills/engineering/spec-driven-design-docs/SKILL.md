---
name: spec-driven-design-docs
description: >
  Spec-driven workflow for non-trivial changes: a dated design spec (problem, context,
  decision, contract, flows, edge cases, data model, rollout, acceptance tests), a
  paired implementation plan with reversible phases, and ADRs for architecture-level
  decisions. Covers naming, Mermaid diagrams as code, review gates, and how specs
  relate to READMEs. Use when starting a feature, refactor, migration or integration
  that spans more than one file, service or deploy — or when asked to "write a spec",
  "plan this", or "document the decision".
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <feature-slug>
---

# Spec-Driven Design Docs

Code is the cheapest place to discover a design is wrong only after it is the most
expensive place to fix it. A short spec, reviewed before implementation, moves the
argument to where it costs minutes instead of rewrites.

## Reference docs

| Topic | Read |
|---|---|
| Copy-paste templates for spec, plan and ADR | `docs/templates.md` |

## 1. Three document types, three jobs

| Doc | Answers | Lifetime | Who reads it |
|---|---|---|---|
| **Spec** (design) | *What* are we building and *why*, with which contract and edge cases | Frozen once implemented; status updated | Reviewers before coding; maintainers later for intent |
| **Plan** (implementation) | *How* and in what order; each phase reversible | Done when all tasks ship | Implementer (human or agent), reviewer of each PR |
| **ADR** | *Which architectural option* we chose over others and the consequences | Permanent; superseded, never edited | Anyone asking "why is it built this way?" |
| **README** | What the system *is now* and how to run it | Always current | Everyone, first |

The spec is the plan of record; the README is the current state. When they disagree
after implementation, the README is updated (see `docs-reconciliation`).

## 2. When to write which

| Change | Spec | Plan | ADR |
|---|---|---|---|
| Bug fix, small refactor, one-file change | — | — | — |
| Feature touching 2+ modules or a public contract | ✔ | ✔ | — |
| Schema migration, data backfill, cutover | ✔ | ✔ (with rollback per phase) | if the model changes |
| New service, new datastore, new integration style, framework swap | ✔ | ✔ | ✔ |
| Choosing between viable architectures | short | — | ✔ |

If you cannot write the acceptance tests in the spec, the requirement is not understood
yet — go back to the analyst hat (`senior-engineer-mindset`).

## 3. Layout and naming

```
docs/
  specs/  2026-03-02-order-inbox-design.md
          2026-03-02-order-inbox.mmd          # diagram source next to the spec
  plans/  2026-03-02-order-inbox.md           # same date + slug as its spec
  adr/    001-inbox-over-direct-processing.md
          002-ledger-append-only.md
  runbooks/ 2026-03-10-order-inbox-cutover.md
```

- Date prefix = the day the spec was opened. It sorts chronologically and survives renames.
- Spec and plan share the slug so tooling and humans pair them.
- ADRs are numbered sequentially; never renumber, never delete.
- Diagrams as code (Mermaid `.mmd` or fenced ```mermaid blocks) committed next to the spec so they diff in review. Rendered PNGs, if any, are build artifacts.

## 4. What a good spec contains

1. **Context and problem** — current behavior, why it hurts, evidence (metrics, incidents).
2. **Goal and non-goals** — explicit out-of-scope list stops scope creep in review.
3. **Decision** — the chosen design in one paragraph, then detail.
4. **Contract** — request/response or event schema, status codes, versioning.
5. **Flows and edge cases** — the flow table from `senior-engineer-mindset/docs/flow-enumeration.md`.
6. **Data model** — new/changed tables, keys, constraints, indexes, migration notes.
7. **Infra and permissions** — new resources, IAM changes, config parameters.
8. **Invariants** — what must always be true (e.g. "an order has exactly one active invoice").
9. **Rollout and rollback** — flags, dual-write, backfill, cutover order, how to undo.
10. **Verification** — acceptance tests by name, plus manual checks with exact commands.
11. **Open questions** — each with an owner; none may block the decision itself.

## 5. What a good plan contains

- **Global constraints** — repeated from the spec: no breaking change to X, zero regression on Y.
- **File map** — which files are created or modified, so reviewers see the blast radius.
- **Tasks in order**, each with: goal, files, test-first steps, validation, and **rollback**.
- Each task leaves the system **deployable**. If a task cannot be rolled back, call it out and gate it.
- **Self-review** section at the end: re-check every spec requirement maps to a task.

For migrations, prefer **expand → dual-write → backfill → switch readers → contract**.
Each step is independently reversible; the destructive "contract" step comes last and
only after a baseline comparison passes.

## 6. What a good ADR contains

Context (forces, constraints), Decision, **Alternatives considered and why rejected**,
Consequences (positive and negative), Risks with mitigations, Status
(`Proposed → Accepted → Superseded by ADR-00N`). An ADR without rejected alternatives
is a press release, not a decision record.

## 7. Review gates

| Gate | Before | Reviewer checks |
|---|---|---|
| Spec review | Any code | Problem real? Contract complete? Every flow has a test name? Rollback exists? |
| Plan review | First PR | Tasks small, ordered, each reversible? File map matches spec? |
| Implementation PRs | Merge | PR references spec + task number; tests named in spec exist |
| Close-out | Marking done | Spec status updated, README reconciled, ADR accepted |

Keep specs short enough to be read in one sitting (aim for under 200 lines). If it is
longer, split the feature or move reference material to an appendix file.

## 8. Working with agents

- Give the agent the spec and the specific plan task, not the whole backlog.
- Ask it to write the failing tests named in the spec first.
- After each task, the agent updates the plan checkbox and notes deviations — a deviation
  that changes the contract goes back to the spec, not just the code.

## Anti-patterns

- Spec written **after** the code to satisfy a process — it documents, it does not design.
- Plans with a single "implement everything" task.
- Editing an accepted ADR instead of superseding it.
- Diagrams only as images, impossible to diff.
- Specs that describe the happy path only.

## Checklist

- [ ] Spec has goal, non-goals, contract, flow table, data model, rollout and rollback
- [ ] Every flow in the spec maps to a named acceptance test
- [ ] Plan shares the spec slug; every task is reversible and leaves the system deployable
- [ ] Architecture-level choice captured in an ADR with rejected alternatives
- [ ] Diagrams committed as code next to the spec
- [ ] On completion: spec status updated, README reconciled, plan checkboxes closed

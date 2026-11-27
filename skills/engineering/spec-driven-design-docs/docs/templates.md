# Templates — Spec, Plan, ADR

Copy, fill, delete what does not apply. Keep each document readable in one sitting.

## Spec — `docs/specs/YYYY-MM-DD-<slug>-design.md`

```markdown
# <Feature> — Design

**Date:** YYYY-MM-DD   **Status:** Draft | In review | Approved | Implemented | Superseded
**Owner:** <name or team>   **Plan:** docs/plans/YYYY-MM-DD-<slug>.md   **ADR:** <link or n/a>

## 1. Context and problem
Current behavior, why it is a problem, evidence (metrics, tickets, incidents).

## 2. Goal / non-goals
- Goal: ...
- Out of scope: ...

## 3. Decision
One paragraph: what we will build. Then the details below.

## 4. Contract
Request/response or event schema, status codes, versioning, examples.

## 5. Flows and edge cases
| # | Flow | Expected | Test |
|---|---|---|---|
| H1 | ... | ... | test_... |

## 6. Data model
New/changed tables, keys, constraints, indexes. Migration notes.

## 7. Infra and permissions
New resources, config parameters, IAM changes (least privilege).

## 8. Invariants
- Always true: ...

## 9. Rollout and rollback
Flags, dual-write, backfill, cutover order. How to undo each step.

## 10. Verification
Acceptance tests by name. Manual checks with exact commands and expected output.

## 11. Open questions
| Question | Owner | Blocking? |
|---|---|---|
```

## Plan — `docs/plans/YYYY-MM-DD-<slug>.md`

```markdown
# <Feature> — Implementation Plan

**Spec:** docs/specs/YYYY-MM-DD-<slug>-design.md

## Global constraints
- No breaking change to <contract>.
- Zero regression on <shared path>; baseline: <how it is captured>.

## File map
| File | Change |
|---|---|
| src/orders/inbox.service.ts | new |
| src/orders/orders.module.ts | modify |

## Task 1 — <name>
- **Goal:** ...
- **Files:** ...
- **Steps:**
  - [ ] Write failing test `test_...`
  - [ ] Implement ...
  - [ ] Run `<command>` — expect ...
- **Validation:** ...
- **Rollback:** ...

## Task 2 — <name>
...

## Self-review
- [ ] Every spec requirement maps to a task
- [ ] Every task is reversible and leaves the system deployable
- [ ] Every test named in the spec exists in some task
```

## ADR — `docs/adr/NNN-<slug>.md`

```markdown
# ADR-NNN — <Decision title>

**Date:** YYYY-MM-DD   **Status:** Proposed | Accepted | Superseded by ADR-MMM
**Deciders:** <roles>   **Related spec:** <link>

## Context
Forces, constraints, facts that are already decided.

## Decision
What we choose, stated so it can be checked against the code.

## Alternatives considered
| Option | Pros | Cons | Why rejected |
|---|---|---|---|

## Consequences
- Positive: ...
- Negative / accepted costs: ...

## Risks and mitigations
| Risk | Mitigation |
|---|---|

## Open questions (non-blocking)
```

## Diagram as code — `docs/specs/YYYY-MM-DD-<slug>.mmd`

```mermaid
flowchart LR
  P[Partner] -->|POST webhook| API[API]
  API -->|202 + insert| IN[(inbox)]
  W[Worker every 1 min] -->|claim SKIP LOCKED| IN
  W -->|upsert| O[(orders)]
  W -->|failed x5| DLQ[[review queue]]
```

## Runbook — `docs/runbooks/YYYY-MM-DD-<slug>.md` (for cutovers and migrations)

```markdown
# Runbook — <operation>
## Preconditions
## 0. Freeze writers (how, and how to verify nothing is writing)
## 1. Backup (command; do not continue without it)
## 2. Capture pre-counts / checksums (exact queries)
## 3. Execute steps in order (each with stop-on-error)
## 4. Validate (post-counts must equal pre-counts; spot checks)
## 5. Unfreeze
## Rollback (exact commands to restore from step 1)
```

Rule for runbooks: promote **scripts**, never a migrated database dump — restoring a
dump over a live environment loses everything written during the window.

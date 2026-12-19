# AI Development Workflow

## 1. Purpose

This document gives an overview of the development process for AI agents.

- The **rules** (approval, scope, Git, hard constraints) are defined in `AGENTS.md`.
- The **step-by-step instructions** for each phase are in `.ai/workflows/` (index: `.ai/README.md`).

This document does not repeat either of them.

---

## 2. The Seven Phases

Every development task follows seven phases. "Phase N" in `AGENTS.md`, `CLAUDE.md` and `.ai/` always refers to this table.

| Phase | Name                    | Result                                     | Workflow file  | File changes                  |
| ----- | ----------------------- | ------------------------------------------ | -------------- | ----------------------------- |
| 1     | Task Definition         | Objective, scope and expected result       | `ANALYZE.md`   | Not allowed                   |
| 2     | Analysis                | Understanding of the current state         | `ANALYZE.md`   | Not allowed                   |
| 3     | Planning                | Numbered plan with Git scope               | `PLAN.md`      | Not allowed                   |
| 4     | Approval                | Explicit owner authorization (full/partial) | `PLAN.md`      | Not allowed                   |
| 5     | Implementation          | Approved plan items implemented            | `IMPLEMENT.md` | Allowed within approved scope |
| 6     | Verification            | Checks executed, diff reviewed             | `REVIEW.md`    | Only approved corrections     |
| 7     | Documentation & Closure | Documentation updated, completion report   | `IMPLEMENT.md` | Allowed within approved scope |

No phase may be skipped without explicit authorization from the project owner.

A task may return to an earlier phase if new information requires it.

Setting up a new project from this template uses `INITIALIZE_PROJECT.md`. Its steps are numbered I1–I7 to avoid confusion with the phases above; it follows the same approval rules.

---

## 3. Plan Lifecycle

1. **Phases 1–3:** The plan is created and presented outside the repository (conversation or issue comment).
2. **Phase 4:** The owner approves the whole plan or named items (for example "Approved: A1–A3, B2").
3. **Phase 5, first step:** The approved plan is stored in `docs/plans/` with an approval note, or in the pull request description if the repository keeps no plan files.
4. **Phases 5–7:** Implementation, commits and pushes follow the plan's Git scope. The pull request references the stored plan.

Details: `AGENTS.md`, sections 6 and 8.

---

## 4. Task Lifecycle and Status

| Status            | Description                                        |
| ----------------- | -------------------------------------------------- |
| Backlog           | Identified but not yet prioritized                 |
| Ready             | Requirements sufficiently defined                  |
| Analysis          | Current implementation being investigated          |
| Planning          | Implementation plan being prepared                 |
| Awaiting Approval | Plan presented to project owner                    |
| Approved          | Implementation authorized                          |
| In Progress       | Implementation underway                            |
| Verification      | Changes being tested                               |
| Review            | Results awaiting owner review                      |
| Done              | Accepted and completed                             |
| Blocked           | Progress requires clarification or external action |

A task must not move into implementation before reaching the Approved status.

---

## 5. Larger Tasks

Large features, redesigns and architectural changes require additional planning:

1. Break the objective into smaller tasks with independent acceptance criteria.
2. Identify dependencies between tasks and an implementation sequence.
3. Present the breakdown to the project owner.

Each task follows the complete seven-phase workflow. Approval of an overall roadmap does not authorize the implementation of individual tasks.

---

## 6. Proportionality

All tasks follow the same process, but the depth of analysis, planning and testing should be proportional to the task.

Small tasks should remain lightweight. Never introduce unnecessary process overhead for simple changes.

Every implementation must be traceable to a defined requirement and an approved plan.

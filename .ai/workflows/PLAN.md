# Workflow: Implementation Planning

## 1. Objective

Create a concrete and technically sound implementation plan based on a completed task analysis.

The plan must be detailed enough for the project owner to understand, evaluate and approve the proposed changes, completely or in parts.

This workflow covers phases 3 and 4 (see `docs/AI_WORKFLOW.md`). It is planning only: no file changes (`AGENTS.md`, section 5). The plan is presented in the conversation or, if approved, as an issue comment. It is stored in the repository only after approval (`AGENTS.md`, section 6).

## 2. Prerequisites

Before creating the plan:

- Complete the analysis phase and review its findings.
- Resolve relevant open questions.
- Confirm that the requirements are sufficiently clear.
- Check the hard constraints in `docs/PROJECT_OVERVIEW.md`.
- Review applicable documentation and ADRs.

If essential information is missing, request clarification before proceeding.

## 3. Define the Implementation Approach

Determine the most suitable approach. Consider:

- Existing architecture, patterns and conventions.
- Reuse of existing components.
- Simplicity and maintainability.
- Dependencies and integration points.
- Side effects, security and performance.

Where multiple reasonable approaches exist, briefly compare them and explain the recommendation.

## 4. Number the Plan Items

Number every actionable item so the owner can approve parts of the plan:

- One letter per section or work package (A, B, C …).
- One number per item within it (A1, A2, B1 …).

Each item should describe what changes, why, which files are affected, dependencies on other items, and how the result is verified. Order items by their dependencies. Avoid vague items such as "improve the code".

Large tasks should be split into packages that can be approved and delivered independently.

## 5. Identify File Changes

Provide an explicit list of expected file operations:

| File        | Operation                | Plan items | Planned change |
| ----------- | ------------------------ | ---------- | -------------- |
| [File path] | Create / Modify / Delete | [A1, B2]   | [Description]  |

- List all known affected files and explain why each change is necessary.
- Name affected interfaces.
- Mention when additional files may become necessary.

The list defines the expected implementation scope. The approved plan itself will be stored as `docs/plans/YYYY-MM-DD-<topic>.md` (or in the pull request description, see `AGENTS.md`, section 6); it does not need to be listed.

## 6. Dependencies, Risks and Hard Constraints

- **Dependencies:** required components, tasks or libraries. New or changed packages must be named with their version constraint; installing them must be a separate item (`AGENTS.md`, section 9).
- **Risks:** technical risks, regressions, compatibility concerns, and how they are mitigated.
- **Hard constraints:** state which hard constraints are relevant and how the plan respects them.

## 7. Testing Strategy

For each relevant check (unit, integration, end-to-end, regression, manual, build, lint, static analysis, performance, security), describe:

- What is tested and the expected result.
- How it is executed.
- **Where** it runs: agent environment, owner's local machine, or a specific platform (see `docs/DEVELOPMENT_GUIDELINES.md`, section "Execution Environments").

Checks that the agent cannot run itself must be named as such, with instructions for the owner.

## 8. Git Scope and External Actions

State the Git scope (`AGENTS.md`, section 8):

- Working branch (use the name prescribed by the environment, if any).
- Commits and pushes to that branch: included or not. In ephemeral environments, include them.
- Opening a pull request: included or not.
- Merging is never part of the plan approval.

List any actions outside the repository as separate items, for example creating issues or labels (`AGENTS.md`, section 10).

## 9. Plan Output

Present the plan in this structure:

1. **Objective** – What should be achieved?
2. **Recommended Approach** – How and why?
3. **Plan Items** – Numbered items (section 4).
4. **Expected File Changes** – Table (section 5).
5. **Dependencies, Risks and Hard Constraints** – (section 6).
6. **Testing Strategy** – Including the execution environment (section 7).
7. **Documentation Updates** – Only documents genuinely affected.
8. **Acceptance Criteria** – Measurable conditions for completion.
9. **Git Scope and External Actions** – (section 8).
10. **Scope and Limitations** – What is included and excluded.
11. **Estimated Complexity** – Small, Medium or Large, with the main factors.

The plan sections are numbered 1–11. Plan items in section 3 use letters and numbers (A1, B2 …) so they cannot be confused with the sections.

## 10. Approval

After presenting the plan:

1. Answer questions and revise the plan when requested.
2. Clearly identify the final proposed scope.
3. Wait for explicit approval (`AGENTS.md`, section 5).

Valid approval examples:

- "Plan approved."
- "Approved: A1–A3, B2." (all other items are not approved)

Ambiguous feedback, questions and approval of the general direction do not constitute approval.

## 11. Final Quality Check

Before requesting approval:

- [ ] Analysis findings were incorporated.
- [ ] Plan items are numbered and concrete.
- [ ] Expected file changes are listed.
- [ ] Dependencies, risks and hard constraints are documented.
- [ ] The testing strategy names where each check runs.
- [ ] Documentation updates are considered.
- [ ] Acceptance criteria are measurable.
- [ ] Git scope and external actions are stated.
- [ ] Scope and exclusions are explicit.
- [ ] No files were modified.

## 12. Next Step

Once the project owner approves the plan or named items, proceed to `.ai/workflows/IMPLEMENT.md`.

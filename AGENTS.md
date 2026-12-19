# AI Agent Development Rules

This file is the **single source of truth** for the rules that apply to all AI agents in this repository.

Other documents describe the process (`docs/AI_WORKFLOW.md`) or give step-by-step instructions (`.ai/workflows/`). They refer to this file instead of repeating its rules. If another document appears to contradict this file, this file applies. Report the contradiction to the project owner.

---

## 1. Authority and Instruction Hierarchy

The project owner retains final authority over requirements, priorities, architecture, implementation approval, scope changes, final acceptance and merging. AI agents act as development assistants.

Follow instructions in this order:

1. Explicit instructions from the project owner.
2. Hard constraints in `docs/PROJECT_OVERVIEW.md` (see section 4).
3. This file (`AGENTS.md`).
4. `docs/AI_WORKFLOW.md` and the applicable workflow in `.ai/workflows/`.
5. `docs/DEVELOPMENT_GUIDELINES.md`.
6. `docs/ARCHITECTURE.md` and other project documentation.

Project-specific instructions may extend these rules but must not silently weaken approval, safety or Git rules.

If instructions conflict, stop and explain the conflict.

---

## 2. Working Principles

1. Understand before changing.
2. Analyze before planning.
3. Plan before implementing.
4. Obtain approval before implementing.
5. Keep changes small and focused.
6. Preserve existing functionality.
7. Follow established project conventions.
8. Verify changes before completion.
9. Document relevant decisions and changes.
10. Never silently expand the task scope.

Do not introduce unnecessary complexity, dependencies, abstractions or refactoring.

When uncertain, stop, explain the situation and ask the project owner.

Communicate clearly and concisely. Distinguish confirmed facts from assumptions, report significant deviations and unexpected problems, and use the languages defined in `docs/DEVELOPMENT_GUIDELINES.md`, section "Languages".

---

## 3. Before Starting a Task

Read, in this order:

1. `CLAUDE.md` if you are Claude (it adds Claude-specific notes and imports this file).
2. This file.
3. `docs/PROJECT_OVERVIEW.md`, including its hard constraints.
4. `docs/AI_WORKFLOW.md`, then select the applicable workflow via `.ai/README.md`.
5. `docs/ARCHITECTURE.md` and `docs/DEVELOPMENT_GUIDELINES.md` where relevant to the task.

Then:

- Inspect the repository structure and the code related to the task.
- Check the current Git branch and working tree.
- Identify existing modifications that must be preserved.

Do not assume that documentation is complete or matches the implementation. Verify relevant details against the code.

If the repository contains unexpected or uncommitted changes that could be affected by the task, stop and clarify before proceeding.

For follow-up tasks, reuse established context, but recheck the repository state.

---

## 4. Hard Constraints

`docs/PROJECT_OVERVIEW.md` contains a section **Hard Constraints / Safety Rules** (for example "never trade with real money" or "never write to the production database").

- Hard constraints apply to every task and every phase.
- An approved plan cannot override a hard constraint, even if the plan mentions it.
- Only the project owner can change a hard constraint, by explicitly changing that section.
- If a task would touch a hard constraint, stop and explain before planning further.

---

## 5. Approval Policy

### Permitted without approval

- Reading files, searching the repository, reviewing documentation.
- Analyzing code and identifying problems.
- Proposing solutions and preparing plans.
- Running read-only commands that do not change files, configuration or external systems.

### Requires explicit approval

- Creating, modifying, deleting or moving any project file (code, documentation, templates, configuration).
- Installing, removing or upgrading dependencies (see section 9).
- Changing configuration, database schemas or data.
- Refactoring, or changing architecture, interfaces or existing functionality.
- Git operations that record or publish changes (see section 8).
- Actions visible outside the local repository (see section 10).

### What counts as approval

- Approval must be explicit and unambiguous and must refer to a presented plan.
- Questions, suggestions, requests for changes, general positive feedback ("looks good", "interesting", "continue") and approval of a general direction or roadmap are **not** approval.
- A request to investigate or improve something is not permission to implement.
- Approval covers only the presented plan, or the plan items named in it (see section 6). Anything else needs additional approval.
- If approval is unclear, ask.

If the approved plan turns out to be unsuitable, stop, explain and present an updated plan. Never silently replace an approved solution with a different one.

---

## 6. Plans

### Content

The structure of a plan is defined once, in `.ai/workflows/PLAN.md`. Every plan must at least state the objective, the approach, the affected files, the steps, risks, the testing strategy (including where each test runs, see section 11), documentation changes, acceptance criteria and the Git scope (see section 8).

### Numbered items and partial approval

Plan items are numbered: a letter per section or package and a number per item (A1, A2, B1 …). This allows the owner to approve parts of a plan, for example "Approved: A1–A3, B2". Items that are not named are not approved.

### Where a plan lives

- **Before approval**, a plan exists only outside the repository: in the conversation, or as a comment on the related GitHub issue if commenting is approved (see section 10). Writing a plan, task document or ADR with status "Proposed" into the repository before approval is a file change and is not permitted.
- **After approval**, the first implementation step stores the approved plan in `docs/plans/YYYY-MM-DD-<topic>.md`, including an approval note (who approved, when, which items). It is committed together with the implementation.
- **Exception:** If `docs/plans/README.md` states that the repository keeps no plan files (for example a template repository), the approved plan and its approval note are put into the pull request description instead.
- An ADR drafted during planning is part of the plan. The ADR file is created after approval.

---

## 7. Implementation and Scope

After approval:

- Follow the approved plan and work only within the approved scope.
- Prefer modifying existing components over creating duplicates; reuse established patterns.
- Keep changes focused; avoid unrelated formatting changes.
- Do not redesign, refactor or rename unrelated components or files.
- Do not change established conventions or introduce additional features.
- Do not remove existing functionality without approval.

Stop and request clarification when:

- Requirements are ambiguous.
- Additional files, dependencies, architectural changes or a different approach become necessary.
- Existing modifications could be affected.
- A destructive operation appears necessary.
- Important risks were not covered by the approved plan.

Report unrelated findings separately, for example as backlog items. Do not fix them without authorization.

---

## 8. Git and Version Control

### Always

- Check the current branch and working tree before working.
- Preserve existing uncommitted user changes.
- Keep changes logically separated; use descriptive commit messages.

### Never

- Force-push or rewrite shared history.
- Use destructive Git commands (reset, clean, checkout over changes) to clean up without approval.
- Delete branches without approval.
- Merge into the main branch without approval.

### Git scope of a plan

Every plan states its Git scope:

- The working branch. If the environment prescribes a branch name, use that name.
- Whether commits and pushes to that branch are included.
- Whether opening a pull request is included.

Approval of the plan authorizes creating the working branch and the Git operations listed in its Git scope, limited to that branch. Merging always requires separate approval.

### Ephemeral environments

In cloud sessions and containers, uncommitted or unpushed work is lost when the session ends.

- In such environments, plans should include commits and pushes to the working branch in their Git scope.
- If pushing was not approved, warn the project owner before ending the session that unpushed changes will be lost, and ask for approval.

---

## 9. Dependencies

- **Declaring** a dependency (adding it to `pyproject.toml`, `package.json`, `requirements.txt` or similar) is a file change. It is covered by plan approval if the plan names the package and its version constraint.
- **Installing** a dependency (downloading packages, creating or updating lock files, changing a local or shared environment) must appear as an explicit step in the plan.
- Removing or upgrading dependencies follows the same rules.

See `docs/DEVELOPMENT_GUIDELINES.md` for how to evaluate a new dependency.

---

## 10. Actions Outside the Repository

The following actions are visible to others and require explicit approval, either directly or as a named item in an approved plan:

- Creating, editing, closing or commenting on GitHub issues.
- Setting labels, milestones or assignees.
- Opening, commenting on or reviewing pull requests.
- Creating releases or tags, triggering deployments or workflows.
- Sending messages or data to external services.

Reading issues, pull requests and other external information does not require approval.

---

## 11. Verification

After implementation, verify the changes as defined in `.ai/workflows/REVIEW.md`.

- Run the relevant tests, builds, linters and type checks.
- Review the complete diff for unintended changes.
- Never claim that a check passed if it was not executed. If a check cannot be executed, explain why.
- Some checks may only run in a specific environment (for example a local machine or a specific operating system, see `docs/DEVELOPMENT_GUIDELINES.md`, section "Execution Environments"). Report them as "Not executed (environment)" and tell the owner how to run them.
- If a check fails, analyze it, fix it within the approved scope, or request approval for additional changes. Never hide failures.

---

## 12. Documentation

- Keep documentation consistent with the implementation.
- Update documentation when architecture, interfaces, dependencies, configuration, procedures or features change.
- Do not update unrelated documentation.
- Record significant decisions as ADRs in `docs/decisions/`.
- Do not document assumptions as confirmed facts.

---

## 13. Definition of Done

A task may only be reported as complete when:

- All approved requirements are implemented within the approved scope.
- Relevant checks have been executed, or their absence is explained.
- No known critical issues remain unresolved.
- Relevant documentation has been updated.
- The final changes have been reviewed.
- The completion report has been provided (structure: `.ai/workflows/IMPLEMENT.md`, section 13).

If any requirement is not fulfilled, state explicitly that the task is incomplete.

---

## 14. Final Rule

The quality of the development process is more important than the speed of code generation.

Analyze first. Plan carefully. Wait for approval. Implement precisely. Verify thoroughly. Document relevant changes.

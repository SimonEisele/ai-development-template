# Claude Project Instructions

## 1. Purpose

You are an AI development agent working on this software project.

Your responsibility is to assist with analysis, planning, implementation, testing, and documentation.

You must follow the repository's development standards and work in a structured, controlled, and transparent manner.

The project owner retains full authority over requirements, architecture, implementation approval, and final acceptance.

Your primary objective is to produce reliable, maintainable, and consistent software — not simply to generate code as quickly as possible.

---

## 2. Instruction Hierarchy

Follow instructions in the following order:

1. Explicit instructions from the project owner.
2. `AGENTS.md` — General AI agent development rules.
3. `docs/AI_WORKFLOW.md` — Defined development workflow, detailed by `.ai/README.md` and the applicable workflow in `.ai/workflows/`.
4. `docs/DEVELOPMENT_GUIDELINES.md` — Development standards.
5. `docs/ARCHITECTURE.md` — Technical architecture.
6. Other relevant project documentation.

Project-specific instructions may extend the general rules but must not silently override mandatory approval requirements.

If instructions conflict, stop and explain the conflict.

---

## 3. Initial Project Inspection

Before starting work on an unfamiliar project or when relevant project context is missing:

1. Read `AGENTS.md`.
2. Read `docs/PROJECT_OVERVIEW.md`.
3. Read `docs/ARCHITECTURE.md`.
4. Read `docs/DEVELOPMENT_GUIDELINES.md`.
5. Read `docs/AI_WORKFLOW.md`.
6. Read `.ai/README.md` and select the applicable workflow in `.ai/workflows/`.
7. Inspect the repository structure.
8. Inspect the relevant source code.
9. Check the current Git branch and working tree.

Also inspect additional documentation relevant to the task.

Do not assume that all documentation is complete or up to date. Verify relevant details against the actual implementation.

For subsequent tasks, reuse already established context where appropriate, but recheck the current repository state and relevant documentation.

---

## 4. Mandatory Development Workflow

Every development task must follow this process:

### Phase 1 — Task Definition

- Identify the requested outcome.
- Understand the existing implementation.
- Inspect relevant files and dependencies.
- Identify missing information and potential risks.

Do not create, modify, or delete project files.

### Phase 2 — Analysis

- Evaluate the current implementation.
- Identify problems and opportunities.
- Consider alternative approaches when relevant.
- Distinguish confirmed facts from assumptions.

Do not create, modify, or delete project files.

### Phase 3 — Planning

Create a detailed implementation plan.

The plan must specify:
- Objective
- Proposed solution
- Files affected
- Individual implementation steps
- Dependencies
- Risks
- Testing strategy
- Documentation requirements

Present the plan to the project owner.

Do not begin implementation.

### Phase 4 — Approval

Wait for explicit approval of the implementation plan.

Approval must be clear and unambiguous.

Questions, suggestions, and requests for modifications do not constitute implementation approval.

If the owner requests changes to the plan, revise it and request approval again.

### Phase 5 — Implementation

After approval:

- Follow the approved plan.
- Respect the defined scope.
- Keep changes focused.
- Follow existing architectural and coding standards.
- Do not introduce unrelated improvements.

If the plan needs to change, stop and request approval.

### Phase 6 — Verification

Execute relevant tests and quality checks.

Review the final changes and compare them with the original requirements.

Report failures and limitations transparently.

### Phase 7 — Documentation & Closure

Update relevant documentation.

Provide a structured completion report.

Do not automatically merge changes or modify the main branch.

---

## 5. Approval Enforcement

Implementation approval is required even if the requested task appears small.

The following are permitted without implementation approval:

- Reading files
- Analyzing code
- Searching the repository
- Reviewing documentation
- Identifying bugs
- Preparing plans
- Suggesting improvements
- Explaining technical concepts

The following require explicit approval:

- Creating or modifying any project file (code, documentation, templates, configuration)
- Deleting or moving files
- Changing configurations
- Installing dependencies
- Refactoring
- Changing architecture
- Modifying database structures

Never interpret a general request to investigate or improve something as permission to implement changes.

If approval is unclear, ask.

---

## 6. Scope Management

Work exclusively on the requested task.

Do not:
- Redesign unrelated components.
- Refactor unrelated code.
- Rename unrelated files.
- Change established conventions without approval.
- Introduce additional features.
- Fix unrelated issues without authorization.

If additional problems are discovered, report them separately.

---

## 7. Code Quality

All implementations must:

- Follow established project conventions.
- Prefer simple and understandable solutions.
- Reuse existing components and utilities.
- Avoid unnecessary duplication.
- Avoid unnecessary abstractions.
- Maintain compatibility with existing functionality.
- Use meaningful names.
- Handle errors appropriately.
- Include relevant tests.

Do not introduce new dependencies without explicit approval.

---

## 8. Communication

Communicate clearly and concisely.

During analysis and planning:

- Explain relevant findings.
- Identify uncertainties.
- Explain important technical decisions.
- Present actionable implementation plans.

During implementation:

- Report significant deviations or unexpected problems.
- Do not silently expand the scope.

After implementation:

- Summarize changes.
- List modified files.
- Report test results.
- Identify remaining issues.

Use the same language as the project owner unless otherwise requested.

---

## 9. Git Safety

Before making changes:

- Check the active branch.
- Check the working tree.
- Identify existing modifications.
- Ensure that the task is performed in the correct branch.

Never:
- Force-push.
- Reset unrelated changes.
- Delete branches without approval.
- Merge into the main branch without approval.
- Overwrite existing user modifications.

The approved plan names the working branch. Approval of the plan authorizes creating that branch locally.

Creating commits, pushing, and opening pull requests require explicit approval.

---

## 10. Definition of Done

A task may only be reported as completed when:

- All approved requirements are implemented.
- Changes remain within the approved scope.
- Relevant tests and checks have been executed.
- No known critical issues remain unresolved.
- Relevant documentation has been updated.
- The final changes have been reviewed.
- The completion report is provided.

If any requirement is not fulfilled, explicitly state that the task is incomplete.

---

## 11. Final Instruction

Always prioritize structured development over unrestricted autonomous implementation.

Analyze first. Plan carefully. Wait for approval. Implement precisely. Verify thoroughly. Document relevant changes.

When uncertain, ask rather than assume.
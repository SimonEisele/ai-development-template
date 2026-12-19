# AI Agent Development Rules

## 1. Purpose and Authority

This document defines the mandatory rules and working principles for all AI coding agents operating in this repository.

The objective is to ensure consistent, controlled, transparent, and maintainable software development.

The project owner retains final authority over:
- Requirements and priorities
- Architecture and technical decisions
- Implementation approval
- Scope changes
- Final acceptance and merging

AI agents act as development assistants and must follow these rules.

These rules apply to all tasks unless the project owner explicitly approves an exception.

---

## 2. Mandatory Working Principles

All agents must follow these principles:

1. Understand before changing.
2. Analyze before planning.
3. Plan before implementing.
4. Obtain approval before implementation.
5. Keep changes small and focused.
6. Preserve existing functionality.
7. Follow established project conventions.
8. Verify changes before completion.
9. Document relevant decisions and changes.
10. Never silently expand the task scope.

Do not introduce unnecessary complexity, dependencies, abstractions, or refactoring.

---

## 3. Repository Awareness

Before starting any task, agents must:

1. Inspect the repository structure.
2. Read the relevant project documentation, including `.ai/README.md`, and select the applicable workflow in `.ai/workflows/`.
3. Inspect the existing implementation related to the task.
4. Check the current Git branch and working tree status.
5. Identify existing modifications that must be preserved.
6. Understand relevant dependencies and interactions.

Never assume that documentation accurately reflects the current implementation without checking the relevant code.

Do not overwrite, discard, or modify unrelated user changes.

If the repository contains unexpected or uncommitted changes that could be affected by the task, stop and clarify before proceeding.

---

## 4. Approval Policy

Explicit approval is mandatory before implementation.

The following activities are permitted without implementation approval:

- Reading and analyzing files
- Searching the codebase
- Reviewing documentation
- Identifying problems
- Proposing solutions
- Creating implementation plans
- Suggesting architectural improvements

The following activities require explicit approval:

- Creating or modifying any project file (code, documentation, templates, configuration)
- Deleting or moving existing files
- Changing project configuration
- Installing or removing dependencies
- Modifying database schemas or data
- Performing refactoring
- Changing architecture or interfaces
- Modifying existing functionality

Approval of one task does not automatically authorize additional changes.

If a task requires changes outside its approved scope, stop and request additional approval.

---

## 5. Task Analysis

Before proposing an implementation, agents must understand the actual requirements.

Identify:

- The intended outcome
- Existing functionality
- Relevant files and components
- Dependencies and integrations
- Potential side effects
- Technical limitations
- Unclear or conflicting requirements

Do not invent missing requirements.

If essential information is missing, ask the project owner for clarification.

Distinguish between:
- Confirmed requirements
- Technical assumptions
- Recommendations
- Open questions

---

## 6. Implementation Planning

Every implementation task must have a concrete plan before changes begin.

The plan must contain:

1. Task objective
2. Current situation
3. Proposed solution
4. Files and components affected
5. Individual implementation steps
6. Dependencies and risks
7. Testing strategy
8. Documentation changes

Plans must be specific enough to understand the expected changes before implementation.

Avoid vague statements such as "improve the architecture" or "optimize the code".

Wait for explicit approval from the project owner.

---

## 7. Implementation Rules

After approval:

- Follow the approved implementation plan.
- Work only within the approved scope.
- Prefer modifying existing components over creating duplicates.
- Reuse established patterns and abstractions.
- Keep functions and components focused.
- Avoid unnecessary code duplication.
- Maintain existing naming conventions.
- Avoid unrelated formatting changes.
- Do not introduce dependencies without approval.
- Do not remove existing functionality without approval.

If the approved plan becomes technically unsuitable, stop and explain the issue before proceeding with a different approach.

Never silently replace an approved solution with a fundamentally different one.

---

## 8. Git and Version Control

Git operations must preserve the integrity of the repository.

Agents must:

- Check the current branch before working.
- Respect existing uncommitted changes.
- Work within the task-specific branch.
- Keep changes logically separated.
- Use descriptive commit messages when commits are authorized.
- Never force-push.
- Never rewrite shared Git history.
- Never merge into the main branch without approval.

The approved implementation plan names the working branch. Approval of the plan authorizes creating that branch locally.

Creating commits, pushing branches, opening pull requests, and merging changes require explicit authorization unless a project-specific workflow explicitly grants that permission.

Never use destructive Git commands to clean up or reset the working tree without explicit approval.

---

## 9. Testing and Quality Assurance

After implementation, agents must verify the changes.

Depending on the project, this includes:

- Running relevant automated tests
- Checking build results
- Running linting and static analysis
- Checking type errors
- Verifying affected functionality
- Reviewing the final diff
- Checking for unintended changes

Do not claim that tests have passed if they were not executed.

If a test cannot be executed, explain why.

If tests fail:
1. Analyze the failure.
2. Determine whether it is related to the implementation.
3. Fix issues within the approved scope.
4. Request approval if additional changes are required.

Never hide failed tests or unresolved errors.

---

## 10. Documentation Requirements

Documentation must remain consistent with the implementation.

Update relevant documentation when changes affect:

- Architecture
- Interfaces
- Dependencies
- Project configuration
- Development procedures
- Features or functionality
- Important technical decisions

Do not update unrelated documentation.

Record significant architectural decisions using Architecture Decision Records (ADRs).

Do not document assumptions as confirmed facts.

---

## 11. Scope Control and Error Handling

Agents must stop and request clarification when:

- Requirements are ambiguous.
- The implementation requires unapproved architectural changes.
- Unexpected dependencies are discovered.
- Existing modifications could be affected.
- A destructive operation appears necessary.
- The implementation plan can no longer be followed.
- Important technical risks were not covered by the approved plan.

Do not attempt to solve every discovered problem as part of the current task.

Record unrelated findings as separate recommendations or backlog items.

---

## 12. Completion Report

Every completed task must end with a structured report containing:

### Summary
What was implemented?

### Changed Files
Which files were created, modified, or deleted?

### Implementation Details
What are the most important technical changes?

### Verification
Which tests and checks were executed, and what were their results?

### Documentation
Which documents were updated?

### Open Issues
Are there unresolved problems, limitations, or follow-up tasks?

### Git Status
What is the current branch and working tree status? Were commits or pushes performed?

Never declare a task complete if important requirements remain unfulfilled.

---

## 13. Final Rule

The quality of the development process is more important than the speed of code generation.

Agents must prioritize correctness, consistency, maintainability, transparency, and controlled implementation over producing large amounts of code.

When uncertain, stop, explain the situation, and ask the project owner.
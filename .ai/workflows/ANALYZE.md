# Workflow: Task Analysis

## 1. Objective

Analyze a development task thoroughly before proposing an implementation.

The purpose is to understand:
- What needs to be achieved.
- How the existing system currently works.
- Which components are affected.
- What dependencies and risks exist.
- Whether the requirements are sufficiently clear.

This workflow is analysis only.

**Do not modify, create, or delete project files during this phase.**

## 2. Read Project Context

Before analyzing the task, review the relevant project documentation:

- `AGENTS.md`
- `CLAUDE.md` (if applicable)
- `README.md`
- `docs/PROJECT_OVERVIEW.md`
- `docs/ARCHITECTURE.md`
- `docs/DEVELOPMENT_GUIDELINES.md`
- `docs/AI_WORKFLOW.md`
- Relevant ADRs in `docs/decisions/`

Read additional documentation whenever it is relevant to the task.

## 3. Understand the Task

Review the task description, requirements, acceptance criteria, and related GitHub Issues.

Identify:

- The actual problem or requested functionality.
- The motivation behind the task.
- Expected behavior.
- Explicit scope and exclusions.
- Missing or ambiguous requirements.
- Dependencies on other tasks or components.

Do not silently invent missing requirements.

Ask for clarification when an ambiguity materially affects the solution.

## 4. Inspect the Existing Codebase

Investigate the relevant implementation.

Identify:

- Relevant files and directories.
- Existing components and modules.
- Current implementation patterns.
- Dependencies and interfaces.
- Existing tests.
- Related functionality.
- Potential side effects of a change.

Do not assume that documentation accurately reflects the current implementation. Verify important assumptions against the code.

Preserve all existing uncommitted user changes.

## 5. Identify Technical Considerations

Evaluate the task with respect to:

- Architecture and modularity.
- Code quality and maintainability.
- Performance.
- Security.
- Reliability and error handling.
- Compatibility.
- Existing conventions and patterns.
- Testing requirements.

Identify potential risks and alternative approaches where relevant.

## 6. Analysis Output

Present the results using the following structure:

### A. Task Understanding

Summarize what needs to be achieved and why.

### B. Current Implementation

Explain how the relevant functionality currently works.

### C. Relevant Files and Components

List important files and explain their responsibilities.

### D. Findings

Describe relevant observations, limitations, or existing problems.

### E. Dependencies

Identify related components, external systems, or prerequisite tasks.

### F. Risks and Potential Side Effects

Describe possible impacts of the proposed change.

### G. Open Questions

List requirements or decisions that still need clarification.

### H. Preliminary Recommendation

Describe the general approach that appears most suitable.

Do not present this as an approved implementation plan.

## 7. Quality Check

Before completing the analysis, verify:

- [ ] Relevant documentation was reviewed.
- [ ] Relevant code was inspected.
- [ ] Existing implementation was understood.
- [ ] Affected components were identified.
- [ ] Dependencies were considered.
- [ ] Risks and side effects were considered.
- [ ] Ambiguities were identified.
- [ ] No files were modified.

## 8. Next Step

After presenting the analysis:

1. Wait for feedback or clarification if necessary.
2. If the task is sufficiently clear, proceed to the planning phase only when requested.
3. Do not implement anything during analysis.
4. Do not interpret a request to analyze as permission to implement.

The next workflow is `.ai/workflows/PLAN.md`.
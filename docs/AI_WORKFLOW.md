# AI Development Workflow

## 1. Purpose

This document defines the standardized workflow for all development tasks performed by AI agents.

The workflow ensures that every task is analyzed, planned, approved, implemented, verified, and documented in a consistent manner.

It applies to all project types and programming languages.

The project owner must retain control over implementation decisions and approval.

---

## 2. Workflow Overview

Every development task follows seven mandatory phases:

| Phase | Name                    | Result                                 |
| ----- | ----------------------- | -------------------------------------- |
| 1     | Task Definition         | Clear task requirements                |
| 2     | Analysis                | Understanding of the current state     |
| 3     | Planning                | Detailed implementation plan           |
| 4     | Approval                | Explicit owner authorization           |
| 5     | Implementation          | Approved changes completed             |
| 6     | Verification            | Quality and requirement checks         |
| 7     | Documentation & Closure | Recorded results and completion report |

No phase may be skipped without explicit authorization from the project owner.

Detailed instructions for the individual phases are provided in `.ai/workflows/` (see `.ai/README.md`):

| Phase                     | Workflow file           |
| ------------------------- | ----------------------- |
| 1–2 Definition & Analysis | `ANALYZE.md`            |
| 3–4 Planning & Approval   | `PLAN.md`               |
| 5 Implementation          | `IMPLEMENT.md`          |
| 6 Verification            | `REVIEW.md`             |
| New project setup         | `INITIALIZE_PROJECT.md` |

---

## 3. Phase 1 – Task Definition

### Objective

Establish a clear understanding of what needs to be achieved.

### Required Information

Identify:

- Task objective
- Expected outcome
- Relevant project area
- Functional requirements
- Technical constraints
- Acceptance criteria

### Agent Responsibilities

- Clarify ambiguous requirements.
- Identify missing information.
- Separate mandatory requirements from optional suggestions.
- Define the boundaries of the task.

### Output

A concise task description containing the objective, scope, and expected result.

No implementation is permitted.

---

## 4. Phase 2 – Analysis

### Objective

Understand the existing implementation before proposing changes.

### Required Activities

1. Inspect the relevant repository structure.
2. Read relevant project documentation.
3. Examine existing source files and components.
4. Identify dependencies and interactions.
5. Understand existing conventions and patterns.
6. Identify potential problems and technical limitations.
7. Check for existing functionality that can be reused.

### Analysis Report

Present the following:

#### Current State
How does the relevant part of the project currently work?

#### Findings
What problems, limitations, or improvement opportunities were identified?

#### Relevant Files
Which files and components are involved?

#### Dependencies
Which other components, modules, or systems could be affected?

#### Risks
What potential side effects or technical challenges exist?

#### Open Questions
Which requirements or technical details remain unclear?

### Restrictions

- Do not create, modify, or delete project files.
- Do not refactor existing components.
- Do not install dependencies.
- Do not make configuration changes.

### Output

A structured analysis report.

---

## 5. Phase 3 – Implementation Planning

### Objective

Transform the analysis into a precise and executable implementation plan.

### Required Plan Structure

#### 1. Objective
What exactly will be achieved?

#### 2. Proposed Solution
Describe the technical approach.

#### 3. Scope
Define what is included and excluded.

#### 4. Affected Files
List all files that will be created, modified, or deleted.

#### 5. Implementation Steps
Break the work into logical and sequential steps.

#### 6. Dependencies
Identify required components, libraries, or interfaces.

#### 7. Risks
Describe potential side effects and how they will be handled.

#### 8. Testing Strategy
Define how the implementation will be verified.

#### 9. Documentation
Identify which documents need to be updated.

#### 10. Acceptance Criteria
Define measurable conditions for successful completion.

### Task Size

Tasks should be divided into manageable implementation units.

Prefer several small tasks over one large implementation involving many unrelated components.

If a task is too large, propose dividing it into smaller tasks with independent acceptance criteria.

### Output

A detailed implementation plan ready for review.

No implementation is permitted.

---

## 6. Phase 4 – Approval

### Objective

Obtain explicit authorization before making changes.

Present the complete implementation plan to the project owner.

The owner can:

- Approve the plan.
- Request modifications.
- Reject the proposed approach.
- Request additional analysis.

### Approval Rules

- Approval must be explicit and unambiguous.
- General positive feedback does not constitute approval.
- Approval applies only to the presented plan.
- Changes outside the approved scope require additional approval.

### After Approval

The approved plan becomes the implementation reference.

The agent may begin implementation only after receiving clear authorization.

---

## 7. Phase 5 – Implementation

### Objective

Execute the approved implementation plan.

### Implementation Rules

1. Follow the approved plan.
2. Work only within the approved scope.
3. Implement changes in logical steps.
4. Reuse existing components and functionality.
5. Maintain established project conventions.
6. Avoid unrelated refactoring.
7. Keep changes focused and understandable.
8. Preserve existing functionality.

### Incremental Development

For larger tasks, implement one logical unit at a time.

After each unit:

- Check the affected files.
- Verify that the changes match the plan.
- Identify unexpected side effects.
- Update the implementation status.

Do not continue if a significant deviation becomes necessary.

### Unexpected Changes

If implementation requires:

- Additional files outside the approved scope
- New dependencies
- Architectural modifications
- Changes to existing interfaces
- A different technical approach

Stop and explain the situation.

Present an updated plan and wait for additional approval.

### Output

A completed implementation within the approved scope.

---

## 8. Phase 6 – Verification

### Objective

Verify that the implementation works correctly and fulfills the original requirements.

### Required Checks

Depending on the project:

- Automated tests
- Build verification
- Linting
- Type checking
- Static analysis
- Functional testing
- Integration testing
- Manual inspection
- Review of changed files

### Requirement Verification

Compare the implementation against every acceptance criterion.

Use the following statuses:

- Passed
- Failed
- Not tested
- Not applicable

### Code Review

Inspect the final changes for:

- Unintended modifications
- Duplicate implementations
- Unnecessary complexity
- Inconsistent naming
- Potential regressions
- Missing error handling
- Documentation inconsistencies

### Failed Checks

If a check fails:

1. Investigate the cause.
2. Determine whether it is related to the implementation.
3. Correct issues within the approved scope.
4. Request additional approval if the correction requires scope changes.
5. Repeat the relevant checks.

Never hide failed checks or claim unverified results.

### Output

A verification report with test results and remaining issues.

---

## 9. Phase 7 – Documentation and Closure

### Objective

Ensure that the project documentation and development records reflect the completed work.

### Documentation Updates

Update relevant documents when necessary:

- PROJECT_OVERVIEW.md
- ARCHITECTURE.md
- DEVELOPMENT_GUIDELINES.md
- ROADMAP.md
- BACKLOG.md
- Module documentation
- Architecture Decision Records

Avoid unnecessary documentation changes.

### Completion Report

Every task must conclude with the following structure:

#### Summary
Brief description of the completed work.

#### Implementation
Description of the implemented solution.

#### Changed Files
List of created, modified, and deleted files.

#### Verification
Tests performed and their results.

#### Acceptance Criteria
Status of each acceptance criterion.

#### Documentation
List of updated documents.

#### Open Issues
Remaining problems, limitations, or recommendations.

#### Git Status
Current branch, working tree status, and commit information.

### Final Acceptance

The project owner reviews the result and decides whether the task is accepted.

The agent must not independently merge changes into the main branch.

---

## 10. Task Lifecycle and Status

Tasks should use the following lifecycle:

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

## 11. Handling Larger Tasks

Large features, redesigns, and architectural changes require additional planning.

The agent must:

1. Break the overall objective into smaller tasks.
2. Identify dependencies between tasks.
3. Define an appropriate implementation sequence.
4. Establish acceptance criteria for each task.
5. Present the proposed breakdown to the project owner.

Each implementation task follows the complete seven-phase workflow.

Approval of an overall roadmap does not automatically authorize implementation of every individual task.

---

## 12. Workflow Consistency

All tasks must follow the same general process regardless of their technical complexity.

The level of analysis, planning, and testing should be proportional to the task.

Small tasks should remain lightweight.

Large tasks require more detailed documentation and verification.

Never introduce unnecessary process overhead for simple changes.

---

## 13. Final Principle

Every implementation must be traceable to a defined requirement and an approved plan.

The workflow exists to prevent uncontrolled changes, preserve architectural consistency, and ensure long-term maintainability.

Analyze carefully. Plan precisely. Obtain approval. Implement incrementally. Verify objectively. Document relevant results.
# Workflow: Implementation

## 1. Objective

Implement an explicitly approved development plan while maintaining code quality, project consistency, and scope control.

This workflow covers phases 5 and 7 (see `docs/AI_WORKFLOW.md`). Implementation is only permitted after explicit approval of the plan or of named plan items (`AGENTS.md`, section 5).

## 2. Prerequisites

Before implementation begins, verify:

- [ ] A task analysis has been completed.
- [ ] An implementation plan has been presented.
- [ ] The project owner has explicitly approved the plan or named plan items.
- [ ] It is clear which items are approved and what the Git scope is.
- [ ] Relevant project instructions and guidelines have been reviewed.

If approval is missing or ambiguous, do not implement anything.

## 3. Verify the Development Environment

Before changing files:

1. Inspect the current Git branch and working tree (`AGENTS.md`, section 8).
2. Verify the current project structure and review relevant files again if necessary.
3. Confirm that the implementation matches the approved plan.

If the current branch or working tree creates a risk, stop and inform the project owner.

## 4. Store the Approved Plan

As the first implementation step, store the approved plan as `docs/plans/YYYY-MM-DD-<topic>.md` (`AGENTS.md`, section 6). Add an approval note at the top:

```text
Approval: [who], [date], [approved items, e.g. "all" or "A1–A3, B2"]
Git scope: [branch], [commits/push included?], [pull request included?]
```

If the repository keeps no plan files (`docs/plans/README.md`), put the approved plan with this note into the pull request description instead (`AGENTS.md`, section 6).

Only implement the approved items. Mark items that were not approved as such in the stored plan.

## 5. Follow the Approved Plan

The approved plan items are the implementation boundary. Scope rules: `AGENTS.md`, section 7.

## 6. File and Dependency Changes

Only create, modify or delete files that the approved plan lists. If additional files, dependencies, configuration, interfaces, schemas or architectural changes become necessary, stop, explain why and what the impact is, and request approval for the extension.

Declaring and installing dependencies follows `AGENTS.md`, section 9.

## 7. Implementation Strategy

Implement changes in logical increments.

For each increment:

1. Apply the planned changes.
2. Inspect the result.
3. Check consistency with existing code.
4. Run relevant tests where practical.
5. Continue only when the result is understood.

Avoid making large, unrelated batches of changes.

## 8. Code Quality

All implementation work must follow:

- `AGENTS.md`
- `docs/DEVELOPMENT_GUIDELINES.md`
- `docs/ARCHITECTURE.md`
- Relevant project-specific guidelines

Pay particular attention to:

- Readability and maintainability.
- Clear responsibilities and modularity.
- Consistent naming and formatting.
- Error handling.
- Input validation.
- Security.
- Performance.
- Appropriate testing.

## 9. Handling Unexpected Situations

If the plan cannot be implemented as expected, assumptions prove wrong or the scope would be exceeded, stop, explain the situation and propose an updated plan (`AGENTS.md`, sections 5 and 7). Do not independently redefine the task.

## 10. Documentation

Update relevant documentation when required by the approved plan.

This may include:

- Architecture documentation.
- Module documentation.
- Project overview.
- Technical guidelines.
- ADRs.
- README files.

Documentation must describe the actual implemented state.

Do not mark planned or incomplete functionality as completed.

## 11. Git and Version Control

Follow `AGENTS.md`, section 8, and the Git scope of the approved plan:

- Commit, push and open a pull request only as far as the Git scope includes them.
- In ephemeral environments, push regularly if the Git scope allows it. If it does not, warn the owner before the session ends.
- Never merge without separate approval.

## 12. Implementation Completion

After implementation:

1. Review all modified files.
2. Compare actual changes against the approved plan.
3. Identify deviations.
4. Execute applicable tests.
5. Check for errors and regressions.
6. Verify documentation updates.
7. Prepare a structured implementation report.

Do not declare implementation complete merely because the code has been written.

## 13. Completion Report

This is the only definition of the completion report. Use it after implementation (phase 5) and again, updated, at closure (phase 7).

### A. Summary

What was implemented? Which plan items were approved and which were implemented?

### B. Files Changed

List created, modified and deleted files, including the stored plan in `docs/plans/`.

### C. Implementation Details

Explain important technical changes.

### D. Plan Deviations

Describe deviations or state that none occurred.

### E. Verification

List executed checks and their actual results, using these statuses:

- Passed
- Failed
- Not executed (with reason; "Not executed (environment)" plus instructions for the owner if the check must run elsewhere)
- Not applicable

### F. Acceptance Criteria

Status of each acceptance criterion from the plan.

### G. Documentation

List updated documentation and ADRs.

### H. Open Issues

List known limitations, unresolved problems or follow-up tasks.

### I. Git Status

Current branch, working tree status, commits, pushes and pull request.

### J. Next Step

Recommend the appropriate verification and review steps.

## 14. Next Step

After implementation, proceed to:

`.ai/workflows/REVIEW.md`

Implementation does not automatically mean that the task is complete or approved for merging.
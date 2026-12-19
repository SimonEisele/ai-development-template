# Workflow: Implementation

## 1. Objective

Implement an explicitly approved development plan while maintaining code quality, project consistency, and scope control.

Implementation is only permitted after explicit approval from the project owner.

## 2. Prerequisites

Before implementation begins, verify:

- [ ] A task analysis has been completed.
- [ ] An implementation plan has been presented.
- [ ] The project owner has explicitly approved the plan.
- [ ] The approved scope is clearly documented.
- [ ] Relevant project instructions and guidelines have been reviewed.

If approval is missing or ambiguous, do not implement anything.

## 3. Verify the Development Environment

Before changing files:

1. Inspect the current Git branch.
2. Inspect the working tree and existing uncommitted changes.
3. Verify the current project structure.
4. Review relevant files again if necessary.
5. Confirm that the implementation matches the approved plan.

Never overwrite, discard, or modify unrelated user changes.

Do not perform destructive Git operations.

If the current branch or working tree creates a risk, stop and inform the project owner.

## 4. Follow the Approved Plan

Implement only the approved scope.

Rules:

- Follow the agreed implementation steps.
- Use existing project conventions and architecture.
- Reuse existing functionality where appropriate.
- Keep changes focused and maintainable.
- Avoid unnecessary abstractions and complexity.
- Preserve existing functionality unless explicitly approved otherwise.
- Do not introduce unrelated refactoring.
- Do not silently change requirements.

The approved plan is the implementation boundary.

## 5. File and Dependency Changes

Only create, modify, or delete files that are included in the approved plan.

If additional files become necessary:

1. Stop before making the additional changes.
2. Explain why they are needed.
3. Describe the expected impact.
4. Request approval for the scope extension.

The same applies to:

- New libraries or dependencies.
- Framework changes.
- Database schema changes.
- API changes.
- Configuration changes.
- Architectural changes.
- Changes to build or deployment processes.

Do not install or introduce dependencies without approval.

## 6. Implementation Strategy

Implement changes in logical increments.

For each increment:

1. Apply the planned changes.
2. Inspect the result.
3. Check consistency with existing code.
4. Run relevant tests where practical.
5. Continue only when the result is understood.

Avoid making large, unrelated batches of changes.

## 7. Code Quality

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

## 8. Handling Unexpected Situations

Stop and request guidance if:

- The approved plan cannot be implemented as expected.
- Important assumptions prove incorrect.
- Existing code behaves differently than expected.
- A significant architectural issue is discovered.
- Additional functionality appears necessary.
- A new dependency is required.
- A change could cause significant regressions.
- The implementation would exceed the approved scope.

Explain the situation and propose an updated plan.

Do not independently redefine the task.

## 9. Documentation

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

## 10. Git and Version Control

Follow the repository's Git rules.

- Work on an appropriate feature or fix branch.
- Never force-push.
- Never rewrite shared Git history.
- Never merge into the main branch without explicit approval.
- Do not commit or push without explicit approval.
- Preserve existing user changes.
- Keep changes focused and reviewable.

Creating commits, pushing branches, opening Pull Requests, and merging require the corresponding explicit authorization.

## 11. Implementation Completion

After implementation:

1. Review all modified files.
2. Compare actual changes against the approved plan.
3. Identify deviations.
4. Execute applicable tests.
5. Check for errors and regressions.
6. Verify documentation updates.
7. Prepare a structured implementation report.

Do not declare implementation complete merely because the code has been written.

## 12. Implementation Report

Present the result using this structure:

### A. Summary

What was implemented?

### B. Files Changed

List created, modified, and deleted files.

### C. Implementation Details

Explain important technical changes.

### D. Plan Deviations

Describe deviations or state that none occurred.

### E. Tests and Verification

List executed tests and their actual results.

Distinguish between:
- Passed
- Failed
- Not executed
- Not applicable

### F. Remaining Issues

List known limitations, unresolved problems, or follow-up tasks.

### G. Documentation

List updated documentation and ADRs.

### H. Next Step

Recommend the appropriate verification and review steps.

## 13. Next Step

After implementation, proceed to:

`.ai/workflows/REVIEW.md`

Implementation does not automatically mean that the task is complete or approved for merging.
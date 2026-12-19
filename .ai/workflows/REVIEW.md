# Workflow: Code Review

## 1. Objective

Perform a structured and critical review of implemented changes.

The purpose is to identify:

- Functional defects.
- Deviations from the approved implementation plan.
- Architectural inconsistencies.
- Security vulnerabilities.
- Performance problems.
- Maintainability issues.
- Missing or insufficient tests.
- Documentation gaps.

This workflow covers phase 6 (see `docs/AI_WORKFLOW.md`). File changes are limited to approved corrections (section 13).

The review must be evidence-based and objective.

Do not assume that implementation is correct simply because it was completed successfully.

## 2. Prerequisites

Before starting the review:

- [ ] The implementation phase has been completed.
- [ ] The approved implementation plan is available (`docs/plans/` or the pull request description), including which items were approved.
- [ ] The actual changes can be inspected.
- [ ] Relevant project documentation has been reviewed.

If the implementation is incomplete, clearly state this before proceeding.

## 3. Review the Actual Changes

Inspect the complete set of changes.

Consider:

- Modified files.
- Newly created files.
- Deleted files.
- Changes to configuration.
- Changes to dependencies.
- Changes to interfaces and data structures.
- Changes to tests and documentation.

Use Git diff and relevant project tools to inspect the actual modifications.

Do not rely exclusively on the implementation report.

Preserve all uncommitted user changes.

## 4. Compare Against the Approved Plan

Verify that the implementation matches the approved scope.

Check:

- Were all approved plan items implemented, and only those?
- Were acceptance criteria fulfilled?
- Were only approved files and components changed?
- Were additional dependencies introduced?
- Were architectural decisions respected?
- Were unrelated changes avoided?
- Were deviations documented and approved?

Identify every relevant deviation.

## 5. Functional Review

Evaluate whether the implementation behaves as intended.

Check:

- Correctness of business logic.
- Handling of normal use cases.
- Handling of edge cases.
- Input validation.
- Error handling.
- Unexpected or invalid states.
- Compatibility with existing functionality.
- Potential regressions.

Identify concrete scenarios where the implementation could fail.

## 6. Code Quality Review

Evaluate:

- Readability.
- Maintainability.
- Modularity.
- Separation of responsibilities.
- Naming conventions.
- Code duplication.
- Complexity.
- Consistency with existing patterns.
- Appropriate abstraction.
- Unnecessary implementation complexity.

Do not recommend stylistic changes without a meaningful benefit.

## 7. Security Review

Consider relevant security risks:

- Authentication and authorization.
- Input validation and sanitization.
- Injection vulnerabilities.
- Exposure of sensitive information.
- Unsafe data handling.
- Dependency vulnerabilities.
- Insecure configuration.
- Access control.
- Logging of sensitive data.

Never expose actual credentials or secrets in review output.

## 8. Performance and Reliability

Check for:

- Unnecessary resource consumption.
- Inefficient algorithms or queries.
- Memory leaks.
- Blocking operations.
- Missing timeouts.
- Missing error recovery.
- Race conditions.
- Reliability problems.
- Scalability limitations where relevant.

Focus on realistic risks rather than speculative micro-optimizations.

## 9. Testing Review

Inspect existing and newly added tests.

Verify:

- Important requirements are covered.
- Relevant edge cases are tested.
- Regression tests exist where appropriate.
- Tests are meaningful and reliable.
- Build and lint checks are successful where applicable.

Execute relevant tests when possible.

Clearly distinguish between:
- Tests that were executed and passed.
- Tests that were executed and failed.
- Tests that could not be executed, including "Not executed (environment)" for checks that must run on another machine or platform, with instructions for the owner.
- Tests that were not applicable.

Never claim that a test passed without actually executing it.

## 10. Documentation Review

Verify that:

- Documentation reflects the actual implementation.
- Architecture documentation is updated when required.
- Relevant ADRs exist for significant decisions.
- Instructions and examples remain accurate.
- No outdated or contradictory information was introduced.

## 11. Findings and Severity

Classify findings according to severity:

| Severity      | Description                                                          |
| ------------- | -------------------------------------------------------------------- |
| Critical      | Severe security issue, data loss, or major system failure.           |
| High          | Significant functional defect, security risk, or serious regression. |
| Medium        | Relevant defect or maintainability issue with limited impact.        |
| Low           | Minor issue or improvement opportunity.                              |
| Informational | Observation without an immediate required change.                    |

For every finding, include:

- Severity.
- Affected file or component.
- Description of the problem.
- Why it matters.
- Recommended correction.

Do not report speculative issues as confirmed defects.

## 12. Review Output

Present the review using this structure:

### A. Overall Assessment

Summarize the quality and completeness of the implementation.

### B. Plan Compliance

Describe whether the approved scope was followed.

### C. Findings

List identified issues, ordered by severity.

### D. Functional Correctness

Summarize functional review results.

### E. Security and Performance

Describe relevant findings.

### F. Test Results

List executed checks and their actual results.

### G. Documentation

Describe documentation completeness.

### H. Remaining Risks

List unresolved issues and limitations.

### I. Recommendation

Choose one of the following:

- **Approved for owner review:** No blocking findings identified.
- **Changes required:** Findings must be addressed before approval.
- **Blocked:** Review cannot be completed due to missing information or unresolved problems.

This recommendation is not authorization to merge.

## 13. Handling Review Findings

If corrections are required:

1. Present the findings.
2. Explain the required changes.
3. Identify whether the corrections are within the original approved scope.
4. Request additional approval if the corrections exceed that scope.
5. Apply approved corrections.
6. Repeat the relevant verification and review steps.

Do not silently expand the implementation scope during review.

## 14. Final Approval

The AI agent provides findings and recommendations.

The project owner remains responsible for:

- Accepting the implementation.
- Approving the Pull Request.
- Authorizing the merge.
- Deciding whether the task is complete.

A positive AI review does not replace human approval.

## 15. Completion

After a successful review:

- Ensure all findings are resolved or explicitly accepted.
- Ensure verification results are documented.
- Ensure the implementation report is complete.
- Ensure relevant documentation is current.

The task can then be presented to the project owner for final acceptance.
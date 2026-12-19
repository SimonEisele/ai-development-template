# Workflow: Implementation Planning

## 1. Objective

Create a concrete and technically sound implementation plan based on a completed task analysis.

The plan must be sufficiently detailed for the project owner to understand, evaluate, and approve the proposed changes.

This workflow is planning only.

**Do not modify, create, or delete project files during this phase.**

## 2. Prerequisites

Before creating the plan:

- Complete the analysis phase.
- Review the analysis findings.
- Resolve relevant open questions.
- Confirm that the task requirements are sufficiently clear.
- Review applicable project documentation and architectural decisions.

If essential information is missing, request clarification before proceeding.

## 3. Define the Implementation Approach

Determine the most suitable implementation approach.

Consider:

- Existing project architecture.
- Established coding patterns and conventions.
- Reuse of existing components and functionality.
- Simplicity and maintainability.
- Dependencies and integration points.
- Potential side effects.
- Security and performance implications.

Avoid unnecessary complexity and unrelated refactoring.

Where multiple reasonable approaches exist, briefly compare them and explain the recommendation.

## 4. Define Implementation Steps

Break the implementation into logical, manageable steps.

Each step should describe:

- What needs to be changed.
- Why the change is necessary.
- Which files or components are affected.
- Dependencies on previous steps.
- How the result can be verified.

Order the steps according to their dependencies.

Avoid vague tasks such as "improve the code" or "implement the feature".

## 5. Identify File Changes

Provide an explicit list of expected file operations.

| File        | Operation                | Planned Change |
| ----------- | ------------------------ | -------------- |
| [File path] | Create / Modify / Delete | [Description]  |
| [File path] | Create / Modify / Delete | [Description]  |

Important:

- Identify all known affected files.
- Explain why each change is necessary.
- Identify potentially affected interfaces.
- Do not modify unrelated files.
- Mention when additional files may become necessary.

The list defines the expected implementation scope.

## 6. Dependencies and Risks

Document relevant considerations.

### Dependencies

- [Required components, libraries, systems, or tasks]

### Risks

- [Potential technical risk]
- [Potential regression]
- [Compatibility concern]

### Mitigation

[Explain how identified risks will be reduced or tested.]

## 7. Testing and Verification Plan

Define how the implementation will be verified.

Consider applicable test levels:

- Unit tests
- Integration tests
- End-to-end tests
- Regression tests
- Manual testing
- Build verification
- Linting and static analysis
- Performance or security checks

For each relevant test, describe:

- What is being tested.
- Expected result.
- How the test will be executed.

Do not claim that tests have passed before they have actually been executed.

## 8. Documentation Plan

Identify required documentation updates.

Examples:

- `docs/PROJECT_OVERVIEW.md`
- `docs/ARCHITECTURE.md`
- `docs/ROADMAP.md`
- `docs/BACKLOG.md`
- Relevant ADRs
- Technical module documentation
- README files

Only update documentation that is genuinely affected by the task.

## 9. Implementation Plan Output

Present the complete plan in the following structure:

### A. Objective

What should be achieved?

### B. Recommended Approach

How should the task be implemented and why?

### C. Implementation Steps

Numbered sequence of concrete steps.

### D. Expected File Changes

List of files to create, modify, or delete.

### E. Dependencies and Risks

Relevant dependencies, risks, and mitigation strategies.

### F. Testing Strategy

Tests and verification criteria.

### G. Documentation Updates

Required documentation changes.

### H. Scope and Limitations

Explicitly state what is included and excluded.

### I. Estimated Complexity

Provide a qualitative estimate:

- Small
- Medium
- Large

Explain the main factors influencing the estimate.

## 10. Approval Process

After presenting the plan:

1. Wait for the project owner's review.
2. Answer questions and incorporate requested changes.
3. Revise the plan when necessary.
4. Clearly identify the final proposed scope.
5. Wait for explicit approval.

Valid approval must clearly authorize implementation of the presented plan.

Examples:

- "Plan approved. You may implement it."
- "Approved, but only steps 1–3."

Ambiguous feedback, requests for further explanation, and approval of the general project direction do not constitute implementation approval.

## 11. Approval Boundaries

Approval applies only to the documented implementation plan.

If implementation requires:

- Additional files outside the approved scope.
- New dependencies.
- Architectural changes.
- Significant deviations from the plan.
- Additional functionality.

Stop and request approval before proceeding with those changes.

## 12. Final Quality Check

Before requesting approval:

- [ ] Analysis findings were incorporated.
- [ ] Implementation approach is clearly explained.
- [ ] Implementation steps are concrete.
- [ ] Expected file changes are listed.
- [ ] Dependencies and risks are documented.
- [ ] Testing strategy is defined.
- [ ] Documentation updates are considered.
- [ ] Scope and exclusions are explicit.
- [ ] No files were modified.

## 13. Next Step

Once the project owner explicitly approves the plan, proceed to:

`.ai/workflows/IMPLEMENT.md`

Do not start implementation before approval.
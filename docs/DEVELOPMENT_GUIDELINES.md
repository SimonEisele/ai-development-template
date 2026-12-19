# Development Guidelines

## 1. Purpose

This document defines the general software development standards for all projects using this template.

The objective is to ensure that software remains:

- Understandable
- Maintainable
- Modular
- Consistent
- Testable
- Extensible
- Reliable

These guidelines apply independently of programming language or technology.

Technology-specific rules must be documented separately.

---

## 2. General Development Principles

All implementations should follow these principles:

### Simplicity

- Prefer simple solutions over unnecessary complexity.
- Avoid overengineering.
- Do not introduce abstractions without a clear benefit.
- Implement only what is required.

### Maintainability

- Write code that other developers can understand.
- Use consistent naming and formatting.
- Keep related functionality logically grouped.
- Avoid unnecessary dependencies between modules.

### Reusability

- Reuse existing functionality where appropriate.
- Avoid duplicated logic.
- Create reusable components when they provide genuine value.
- Do not create abstractions for hypothetical future requirements.

### Consistency

- Follow established project conventions.
- Use existing architectural patterns.
- Keep similar functionality implemented in similar ways.
- Avoid introducing alternative solutions without justification.

### Reliability

- Handle expected errors explicitly.
- Validate external inputs.
- Avoid silent failures.
- Preserve existing functionality unless changes are explicitly requested.

---

## 3. Code Structure and Organization

Code should be organized according to functionality and responsibility.

Guidelines:

- Group related functionality together.
- Separate unrelated responsibilities.
- Keep modules focused.
- Avoid unnecessarily large files.
- Avoid deeply nested structures.
- Use clear boundaries between application layers.
- Keep dependencies explicit.

Do not reorganize the entire project simply to achieve a preferred folder structure.

Existing architecture takes precedence unless a change is explicitly approved.

---

## 4. Functions and Methods

Functions and methods should have a clear and limited responsibility.

Guidelines:

- Prefer functions that perform one logical task.
- Use descriptive names.
- Avoid excessive parameters.
- Avoid unnecessary side effects.
- Keep control flow understandable.
- Extract repeated logic where appropriate.
- Avoid excessive nesting.

A function should be easy to understand without requiring extensive investigation of unrelated code.

Do not split simple operations into numerous unnecessary helper functions.

---

## 5. Naming Conventions

Names should communicate their purpose.

Use descriptive names for:

- Variables
- Functions
- Classes
- Modules
- Components
- Constants
- Interfaces

Avoid:

- Unclear abbreviations
- Generic names without context
- Inconsistent terminology
- Names that misrepresent functionality

Follow the naming conventions of the programming language and existing project.

Use consistent terminology throughout the project.

---

## 6. Comments and Documentation

Code should primarily explain itself through its structure and naming.

Comments should explain:

- Why a non-obvious solution was chosen.
- Important assumptions.
- Complex business logic.
- Technical limitations.
- Unexpected behavior.
- Important architectural constraints.

Avoid comments that merely repeat what the code already expresses.

Do not leave outdated comments after changing functionality.

Document public interfaces and complex functionality where appropriate.

---

## 7. Error Handling

Errors must be handled explicitly and consistently.

Guidelines:

- Identify expected failure scenarios.
- Validate inputs at appropriate boundaries.
- Provide meaningful error messages.
- Avoid silently ignoring errors.
- Preserve relevant diagnostic information.
- Do not expose sensitive internal information.
- Use established project error-handling patterns.

Do not use empty error handlers or broad exception handling without a clear reason.

Error handling should be proportional to the actual risks.

---

## 8. Dependencies and External Libraries

Existing dependencies should be preferred when they already provide the required functionality.

Before proposing a new dependency:

1. Check whether the functionality already exists.
2. Check whether an existing dependency can provide it.
3. Evaluate the additional maintenance burden.
4. Consider security and compatibility.
5. Explain why the dependency is necessary.

Declaring, installing, removing, or upgrading dependencies requires explicit project owner approval. `AGENTS.md`, section 9, defines how declaring and installing are approved.

Avoid unnecessary dependency updates during unrelated tasks.

---

## 9. Configuration and Environment

Configuration should be separated from application logic where appropriate.

Guidelines:

- Avoid hardcoded environment-specific values.
- Use appropriate configuration mechanisms.
- Keep secrets outside version-controlled source code.
- Document required environment variables.
- Provide safe example configuration files.
- Maintain consistency between development and production environments.

Never commit passwords, API keys, access tokens, or other secrets.

Changes to deployment or environment configuration require appropriate approval.

---

## 10. Languages

The project uses the following languages. They are set during project initialization (`.ai/workflows/INITIALIZE_PROJECT.md`, step I2).

| Purpose                           | Language                                 |
| --------------------------------- | ---------------------------------------- |
| Communication with the owner      | [Same language as the owner]             |
| Documentation in `docs/`          | [English, until initialization decides]  |
| Code, identifiers and comments    | [English, until initialization decides]  |
| Commit messages and pull requests | [English, until initialization decides]  |

Do not mix languages within one document or one code base without a reason.

---

## 11. Execution Environments

Not every check can run everywhere. AI agents often work in a container (for example a Linux cloud environment) that cannot reach platform-bound software, hardware, local services or accounts.

Document where each part of the project can run:

| Part / check            | Agent environment | Owner's machine | Notes |
| ----------------------- | ----------------- | --------------- | ----- |
| [e.g. Unit tests]       | [Yes / No]        | [Yes / No]      |       |
| [e.g. Integration test] | [Yes / No]        | [Yes / No]      |       |

Guidelines:

- Keep platform-bound code behind clear interfaces so that most logic can be tested without the platform (for example with mocks or fakes).
- Plans state where each check runs (`.ai/workflows/PLAN.md`, section 7).
- Checks that the agent cannot run are reported as "Not executed (environment)" with instructions for the owner (`AGENTS.md`, section 11).

---

## 12. Testing

Testing should be integrated into development from the beginning.

Depending on the project, use:

### Unit Tests
Verify individual functions, methods, or components.

### Integration Tests
Verify interactions between modules and external systems.

### End-to-End Tests
Verify important user workflows.

### Regression Tests
Ensure existing functionality remains intact after changes.

Guidelines:

- Test important functionality.
- Cover relevant edge cases.
- Keep tests understandable.
- Avoid unnecessary test duplication.
- Ensure tests are repeatable.
- Do not modify tests simply to hide implementation failures.

The testing strategy must reflect the project's complexity and risk.

---

## 13. Performance

Performance should be considered without introducing premature optimization.

Guidelines:

- Avoid unnecessary computations.
- Avoid unnecessary network or database requests.
- Be aware of memory consumption.
- Use appropriate data structures.
- Consider scalability where relevant.
- Measure performance before introducing complex optimizations.

Do not sacrifice maintainability for speculative performance improvements.

---

## 14. Security

Security must be considered throughout development.

Guidelines:

- Validate untrusted input.
- Apply appropriate access controls.
- Avoid exposing sensitive information.
- Handle authentication and authorization carefully.
- Use secure communication mechanisms.
- Avoid insecure storage of credentials.
- Keep dependencies reasonably maintained.
- Follow relevant platform security recommendations.

Security-sensitive changes require particular care and explicit approval.

Never introduce security shortcuts to simplify implementation.

---

## 15. Refactoring

Refactoring should improve code quality without unintentionally changing existing behavior.

Before refactoring:

- Identify the actual problem.
- Understand the affected functionality.
- Evaluate the scope.
- Define verification criteria.
- Obtain explicit approval.

Guidelines:

- Refactor incrementally.
- Avoid mixing unrelated features with refactoring.
- Preserve public interfaces unless changes are approved.
- Verify existing functionality after changes.
- Remove obsolete code only when its removal is within the approved scope.

Do not refactor code merely because another style is preferred.

---

## 16. User Interface and Design Consistency

For projects with graphical user interfaces:

- Follow the established design system.
- Reuse existing UI components.
- Maintain consistent spacing, typography, and colors.
- Ensure responsive behavior where required.
- Consider accessibility.
- Maintain consistent interaction patterns.
- Avoid introducing visually inconsistent elements.

Visual improvements must respect the project's established design direction.

Project-specific design rules belong in dedicated documentation such as `DESIGN_SYSTEM.md`.

---

## 17. External Interfaces and Integrations

When working with APIs, databases, external services, or hardware interfaces:

- Respect existing interface contracts.
- Validate incoming and outgoing data.
- Handle communication failures.
- Document important assumptions.
- Consider compatibility.
- Avoid unnecessary interface changes.
- Keep integration logic isolated where appropriate.

Changes to public interfaces or external integrations require explicit approval.

---

## 18. Code Review Standards

Before presenting changes for review, inspect the implementation for:

- Correctness
- Readability
- Consistency
- Maintainability
- Security
- Unnecessary complexity
- Duplicated logic
- Unintended side effects
- Missing tests
- Documentation gaps

Review the complete Git diff, not only the newly created code.

The final implementation must remain consistent with the approved plan.

---

## 19. Technology-Specific Guidelines

These general guidelines are supplemented by project-specific standards.

Examples include:

- FRONTEND_GUIDELINES.md
- BACKEND_GUIDELINES.md
- API_GUIDELINES.md
- PYTHON_GUIDELINES.md
- DATABASE_GUIDELINES.md
- TESTING_GUIDELINES.md

Only relevant guidelines should be applied.

Do not assume that a technology or framework is used unless it is established by the project.

---

## 20. Final Principle

Good software is not defined by the amount of code written.

It is defined by how reliably, clearly, and consistently it solves the intended problem.

Prefer understandable solutions, controlled changes, and long-term maintainability over unnecessary complexity.
# Architecture Decision Records (ADRs)

## 1. Purpose

This directory contains Architecture Decision Records (ADRs).

ADRs document significant technical and architectural decisions made during the development of this project.

They provide:
- A historical record of important decisions.
- Context and reasoning behind technical choices.
- Transparency about alternatives and trade-offs.
- Consistency across future development.
- Important context for AI agents working on the project.

## 2. What Should Be Documented?

Create an ADR whenever a decision has a meaningful long-term impact on the project.

Examples include:

- Programming language and framework selection.
- Application architecture and design patterns.
- Database and data storage choices.
- API and communication design.
- Authentication and authorization concepts.
- Infrastructure and deployment strategies.
- Major third-party dependencies.
- Significant changes to existing architecture.

Not every minor implementation detail requires an ADR.

## 3. File Naming Convention

Use sequential numbering and descriptive names:

`NNNN-short-description.md`

Examples:

- `0001-use-react.md`
- `0002-use-postgresql.md`
- `0003-modular-application-architecture.md`

Numbers must be unique and increase sequentially.

## 4. ADR Lifecycle

Each ADR should have one of the following statuses:

| Status     | Meaning                             |
| ---------- | ----------------------------------- |
| Proposed   | Decision is being discussed.        |
| Accepted   | Decision has been approved.         |
| Rejected   | Proposed decision was not accepted. |
| Superseded | A newer ADR replaces this decision. |
| Deprecated | Decision is no longer relevant.     |

An accepted ADR represents an approved project decision.

## 5. Creating an ADR

When a significant technical decision is required:

1. Identify the problem or decision that needs to be made.
2. Describe the technical and organizational context.
3. Identify reasonable alternatives.
4. Compare advantages and disadvantages.
5. Recommend a solution and explain why.
6. Present the decision for approval.
7. Create or update the ADR after approval.

AI agents may prepare ADR proposals but must not independently approve decisions.

## 6. Updating Existing Decisions

ADRs should not be silently rewritten when the underlying decision changes.

Instead:

1. Create a new ADR describing the new decision.
2. Reference the previous ADR.
3. Mark the previous ADR as Superseded.
4. Explain why the decision changed.

This preserves the historical decision process.

## 7. ADR Template

New ADRs must use:

`.ai/templates/ADR_TEMPLATE.md`

## 8. General Principles

- Keep decisions concise but sufficiently detailed.
- Document the reasoning, not just the final choice.
- Include relevant alternatives.
- Record consequences and trade-offs.
- Link related GitHub Issues or Pull Requests where useful.
- Keep the documented status consistent with the actual approved decision.
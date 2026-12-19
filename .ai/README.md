# AI Development Workflows

## 1. Purpose

This directory contains the workflows and templates used by AI agents during software development.

The workflows define how tasks must be analyzed, planned, implemented, reviewed, and documented.

The goal is to ensure consistent, controlled, and transparent AI-assisted development.

## 2. Mandatory Rules

Before starting any task, the AI agent must:

1. Read the root-level `AGENTS.md`.
2. Read the root-level `CLAUDE.md` when using Claude.
3. Read `docs/AI_WORKFLOW.md`.
4. Identify the appropriate workflow from this directory.
5. Follow the selected workflow completely.

The universal approval policy always applies.

No implementation or file modifications are allowed before explicit approval of the corresponding plan.

## 3. Available Workflows

| Workflow               | Purpose                                            | File Changes                           |
| ---------------------- | -------------------------------------------------- | -------------------------------------- |
| Project Initialization | Prepare a new project based on this template       | Only after approval                    |
| Analysis               | Understand and evaluate a task                     | Not allowed                            |
| Planning               | Create a detailed implementation plan              | Not allowed                            |
| Implementation         | Execute an approved plan                           | Allowed within approved scope          |
| Review                 | Review existing changes and implementation quality | Not allowed unless separately approved |

### Project Initialization

File: `INITIALIZE_PROJECT.md`

Use when:

- A new repository has been created from this template.
- A new project needs to be configured.
- Generic template documentation needs to be adapted.

### Analysis

File: `ANALYZE.md`

Use when:

- A new task is introduced.
- A bug needs investigation.
- An existing implementation needs to be understood.
- Technical feasibility needs to be evaluated.

### Planning

File: `PLAN.md`

Use when:

- Analysis is complete.
- A concrete implementation approach needs to be developed.
- The scope, affected files, risks, and tests must be defined.

### Implementation

File: `IMPLEMENT.md`

Use only when:

- Analysis is complete.
- An implementation plan exists.
- The project owner has explicitly approved that plan.

### Review

File: `REVIEW.md`

Use when:

- An implementation is complete.
- A pull request needs review.
- Changes must be compared against the approved plan.
- Code quality, security, tests, and documentation need verification.

## 4. Standard Task Workflow

Every development task follows this sequence:

1. **Task Definition** – Understand the requested outcome.
2. **Analysis** – Inspect the existing implementation and identify relevant constraints.
3. **Planning** – Define the implementation approach and affected files.
4. **Approval** – Present the plan and wait for explicit authorization.
5. **Implementation** – Execute only the approved scope.
6. **Verification** – Run relevant tests and quality checks, and review the result.
7. **Documentation & Closure** – Update relevant documentation and provide the completion report.

A task may return to an earlier phase if new information requires it.

## 5. Workflow Selection

Use the following decision rules:

- New project based on this template → `INITIALIZE_PROJECT.md`
- New feature, bug, or improvement → `ANALYZE.md`
- Analysis completed and implementation requested → `PLAN.md`
- Explicit approval received → `IMPLEMENT.md`
- Implementation completed → `REVIEW.md`

Do not skip phases.

Do not interpret general statements such as "looks good", "interesting", or "continue" as approval to implement a previously proposed plan unless the authorization is unambiguous.

## 6. Templates

Reusable templates are stored in:

- `templates/TASK_TEMPLATE.md`
- `templates/ADR_TEMPLATE.md`

Use the task template for structured task documentation.

Use the ADR template for significant architectural or technical decisions.

## 7. Project-Specific Extensions

Projects may introduce additional workflows and templates.

Examples:

- Database migration workflow
- API development workflow
- Frontend development workflow
- Hardware integration workflow
- Deployment workflow
- Release workflow

Project-specific extensions must not weaken the universal approval, security, and Git rules.

## 8. Source of Truth

The repository is the central source of truth.

Use:

- GitHub Issues for individual tasks.
- `docs/` for project knowledge and technical documentation.
- `docs/decisions/` for architecture decision records.
- `.ai/` for AI workflows and reusable templates.
- Git history and pull requests for development history.

Do not rely on conversation history as the only documentation of important decisions.

## 9. Final Rule

When uncertain which workflow applies, stop and ask the project owner.

Never skip the approval process to save time.
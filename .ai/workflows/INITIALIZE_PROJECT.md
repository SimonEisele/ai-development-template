# Project Initialization Workflow

## 1. Purpose

This workflow defines how an AI agent initializes a new software project based on this development template.

The goal is to transform the generic template into a project-specific development environment while preserving all universal development principles and approval rules.

Project initialization is a documentation and configuration task. It does not automatically authorize implementation of application features.

## 2. Initialization Principles

The AI agent must:

- Understand the project before modifying project-specific documentation.
- Preserve universal workflow and safety rules.
- Replace generic placeholders with confirmed project information.
- Clearly distinguish confirmed facts from assumptions.
- Avoid inventing requirements, technologies, or architectural decisions.
- Identify missing information and unresolved questions.
- Keep the initialization process transparent.
- Obtain approval before making changes.

## 3. Phase 1 – Repository Inspection

Inspect the complete repository and identify:

- Existing folder structure.
- Existing documentation.
- Current Git branch and working tree state.
- Existing source code and tests.
- Configured technologies and dependencies.
- Existing CI/CD configuration.
- Project-specific instructions.

Read at least:

- `README.md`
- `AGENTS.md`
- `CLAUDE.md`
- `docs/PROJECT_OVERVIEW.md`
- `docs/ARCHITECTURE.md`
- `docs/DEVELOPMENT_GUIDELINES.md`
- `docs/AI_WORKFLOW.md`
- `docs/ROADMAP.md`
- `docs/BACKLOG.md`

Do not overwrite existing project information.

## 4. Phase 2 – Project Understanding

Determine the following information:

### Basic Information

- Project name
- Project purpose
- Problem being solved
- Target users
- Main use cases

### Technical Context

- Project type
- Programming languages
- Frameworks and libraries
- Runtime environment
- Deployment environment
- External services and integrations
- Database and data storage requirements

### Development Context

- Existing implementation or greenfield project
- Current development status
- Important constraints
- Known technical requirements
- Testing requirements

### Open Questions

Collect all information that is missing, ambiguous, or requires a decision.

Do not silently make important assumptions.

## 5. Phase 3 – Initialization Plan

Create an initialization plan before modifying files.

The plan must identify:

- Documentation that needs to be completed.
- Template placeholders that need to be replaced.
- Project-specific instructions that need to be added.
- Technology-specific guidelines that may be required.
- Missing folders or configuration files.
- Potential architectural decisions.
- Open questions requiring user input.

For each planned change, explain its purpose.

Clearly distinguish between:

- Required initialization changes.
- Recommended improvements.
- Optional future enhancements.

## 6. Phase 4 – Approval

Present the initialization plan to the project owner.

Wait for explicit approval before changing files.

Approval must clearly identify the scope of authorized changes.

Approval of project initialization does not authorize:

- Implementing application features.
- Installing new dependencies.
- Changing existing application logic.
- Making unapproved architectural decisions.
- Deploying the application.

If additional decisions become necessary, stop and request approval.

## 7. Phase 5 – Project Documentation

After approval, initialize the project documentation.

### README.md

Replace generic template descriptions with:

- Project name.
- Project purpose.
- Main features.
- Technology overview.
- Setup instructions, if known.
- Development instructions.
- Links to relevant documentation.

### docs/PROJECT_OVERVIEW.md

Document:

- Project purpose.
- Problem and motivation.
- Goals and non-goals.
- Target users.
- Requirements.
- Main features.
- Constraints.
- Terminology.
- Open questions.

### docs/ARCHITECTURE.md

Document the known technical architecture.

Include only confirmed decisions.

Mark unresolved architectural questions explicitly.

### docs/DEVELOPMENT_GUIDELINES.md

Keep universal guidelines.

Add or reference technology-specific guidelines where necessary.

### docs/ROADMAP.md

Create an initial roadmap based on confirmed goals and priorities.

Do not treat roadmap entries as implementation approval.

### docs/BACKLOG.md

Collect known ideas, features, improvements, and unresolved tasks.

Use GitHub Issues as the source of truth for individual actionable tasks.

### CLAUDE.md and AGENTS.md

Preserve all universal agent rules.

Add project-specific instructions only where necessary.

Do not weaken or override approval requirements.

## 8. Phase 6 – Technical Initialization

Depending on the project, identify whether additional configuration is required.

Examples:

- Technology-specific `.gitignore` rules.
- Dependency management.
- Build configuration.
- Test configuration.
- Formatting and linting.
- CI/CD workflows.
- Environment variable examples.
- Development scripts.

Do not introduce unnecessary tools or dependencies.

Explain all proposed technical changes and obtain approval before applying them.

## 9. Phase 7 – Verification

After initialization:

- Check that documentation is consistent.
- Check that no important template instructions were removed.
- Verify that project-specific information is clearly distinguished from assumptions.
- Check that referenced files and folders exist.
- Check that no secrets or local configuration files were added.
- Verify any configuration changes where possible.

Do not claim that unexecuted checks have passed.

## 10. Completion Report

Provide a structured report:

### Project Summary

Short description of the initialized project.

### Files Created or Updated

List all changed files and explain their purpose.

### Technical Context

Summarize confirmed technologies and architecture.

### Open Questions

List unresolved decisions and missing information.

### Recommended Next Steps

Suggest the most useful next development tasks.

### Verification

Report completed checks and remaining limitations.

## 11. Final Rule

Project initialization establishes the foundation for development.

It does not authorize implementation of application functionality.

All future development tasks must follow the standard workflow:

Analysis → Planning → Approval → Implementation → Verification → Documentation.
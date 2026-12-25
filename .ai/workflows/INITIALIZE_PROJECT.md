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

### Hard Constraints and License

Ask the project owner:

- What must never happen, regardless of any plan or approval?
- Which license applies to the project?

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

Project initialization is a large change as defined in `AGENTS.md`. Present the plan and wait for approval.

Approval of project initialization does not authorize:

- Implementing application features.
- Installing new dependencies.
- Changing existing application logic.
- Making unapproved architectural decisions.
- Deploying the application.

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

- Purpose, including target users and the problem being solved.
- Non-goals.
- Terminology.

### docs/ARCHITECTURE.md

Document the known technical architecture.

Include only confirmed decisions.

Mark unresolved architectural questions explicitly.

### docs/DEVELOPMENT_GUIDELINES.md

Keep universal guidelines.

Add or reference technology-specific guidelines where necessary.

### AGENTS.md

Fill in the Project and Commands sections with confirmed information. Enter the hard constraints named by the project owner, or remove the example if there are none. Run each command that is safe locally.

Keep the remaining rules unchanged unless the project owner asks for a change. `CLAUDE.md` only imports this file and stays as it is.

### LICENSE

Keep, replace or delete the file according to the project owner's answer. If it is kept, check the copyright line.

### Tasks and Milestones

Propose GitHub Issues and Milestones for known tasks, ideas and open questions.

## 8. Phase 6 – Technical Initialization

Depending on the project, identify whether additional configuration is required.

Examples:

- Technology-specific `.gitignore` rules.
- Dependency management.
- Build configuration.
- Test configuration.
- Formatting and linting.
- CI/CD workflows, starting from `.github/workflows/tests.yml.example`.
- Environment variable examples.
- Development scripts.

Do not introduce unnecessary tools or dependencies.

Include all proposed technical changes in the initialization plan.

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

All later tasks follow the rules in `AGENTS.md`.

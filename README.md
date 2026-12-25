# AI Development Template

A reusable foundation for structured, AI-assisted software development. It provides agent rules, short workflows, documentation templates and GitHub templates for any type of software project.

AI agents support the implementation. The project owner decides on requirements, architecture, approvals and merges.

## Getting Started

### New project

1. Create a new repository from this template.
2. Ask your agent to follow `.ai/workflows/INITIALIZE_PROJECT.md`.

### Existing project

1. Give your agent access to this template and to your repository.
2. Ask it to follow `.ai/workflows/ADOPT_EXISTING_PROJECT.md`.

## Workflow

`AGENTS.md` is the single source for all agent rules, including which changes count as small or large.

- **Small change:** implement on a branch, verify, report.
- **Large change:** analyze and plan (`.ai/workflows/PLAN.md`), wait for approval, implement, review (`.ai/workflows/REVIEW.md`), report.

Tasks, ideas and milestones are tracked in GitHub Issues and Milestones.

## Repository Structure

```text
AGENTS.md              Rules for all AI agents
CLAUDE.md              Imports AGENTS.md for Claude
.ai/workflows/         Initialize, adopt, plan and review
.ai/templates/         Template for Architecture Decision Records
.github/               Issue and pull request templates, CI example
docs/                  Project documentation
  PROJECT_OVERVIEW.md        Purpose, non-goals and terminology
  ARCHITECTURE.md            Technical architecture
  DEVELOPMENT_GUIDELINES.md  Code standards
  decisions/                 Architecture Decision Records
src/, tests/           Created during project initialization
```

## License

This template is available under the MIT License, see `LICENSE`.

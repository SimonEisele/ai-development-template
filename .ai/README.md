# AI Workflows and Templates

This directory contains the step-by-step workflows and reusable templates for AI agents.

The rules are defined in `AGENTS.md`. The process overview is in `docs/AI_WORKFLOW.md`. This file is only an index.

## 1. Workflows

| Workflow file                     | Use when                                                      | Phases                  |
| --------------------------------- | ------------------------------------------------------------- | ----------------------- |
| `workflows/INITIALIZE_PROJECT.md` | A new repository has been created from this template          | Own steps I1–I7         |
| `workflows/ANALYZE.md`            | A new feature, bug or improvement needs to be understood      | 1–2                     |
| `workflows/PLAN.md`               | Analysis is complete and an implementation plan is needed     | 3–4                     |
| `workflows/IMPLEMENT.md`          | The owner has explicitly approved the plan (or named items)   | 5, 7                    |
| `workflows/REVIEW.md`             | An implementation or pull request needs to be verified        | 6                       |

When it is unclear which workflow applies, ask the project owner.

## 2. Templates

| Template                       | Purpose                                                                     |
| ------------------------------ | --------------------------------------------------------------------------- |
| `templates/PROJECT_BRIEF.md`   | Filled in by the owner before project initialization                       |
| `templates/TASK_TEMPLATE.md`   | Structured task description (GitHub issue or conversation, see the template) |
| `templates/ADR_TEMPLATE.md`    | Architecture Decision Records in `docs/decisions/`                          |

## 3. Project-Specific Extensions

Projects may add workflows and templates, for example for database migrations, API development, deployments or releases.

Project-specific extensions must not weaken the rules in `AGENTS.md`.

## 4. Where Information Lives

| Information                     | Location                        |
| ------------------------------- | ------------------------------- |
| Individual tasks                | GitHub Issues                   |
| Approved plans                  | `docs/plans/` (or the pull request description, see `docs/plans/README.md`) |
| Project knowledge               | `docs/`                         |
| Architecture decisions          | `docs/decisions/`               |
| AI workflows and templates      | `.ai/`                          |
| Development history             | Git history and pull requests   |

Do not rely on conversation history as the only record of important decisions. Plans are recorded once approved (`AGENTS.md`, section 6).

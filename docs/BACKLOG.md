# Project Backlog

## 1. Purpose

This document provides a high-level overview of known open tasks, ideas, and potential improvements.

It complements the project roadmap and GitHub Issues.

The backlog helps to:
- Collect ideas and potential improvements.
- Identify missing functionality.
- Keep track of larger open topics.
- Prioritize future development.
- Maintain an overview of upcoming work.

## 2. Backlog Management

GitHub Issues are the primary source of truth for individual development tasks.

This document is intended for:
- High-level tasks and initiatives.
- Ideas that have not yet been turned into GitHub Issues.
- Larger topics that require further analysis.
- A compact overview of development priorities.

Do not maintain detailed task descriptions in multiple places.

## 3. Backlog Items

| ID   | Title        | Description         | Priority          | Status    | GitHub Issue |
| ---- | ------------ | ------------------- | ----------------- | --------- | ------------ |
| B001 | [Task title] | [Short description] | [High/Medium/Low] | [Backlog] | [#123 / N/A] |
| B002 | [Task title] | [Short description] | [High/Medium/Low] | [Backlog] | [#124 / N/A] |
| B003 | [Task title] | [Short description] | [High/Medium/Low] | [Backlog] | [#125 / N/A] |

## 4. Ideas and Future Improvements

Collect ideas that may be useful but are not yet defined as concrete tasks.

- [Idea 1]
- [Idea 2]
- [Idea 3]

Ideas must be evaluated before becoming implementation tasks.

## 5. Blocked or Unresolved Items

| Item   | Reason              | Required Action        |
| ------ | ------------------- | ---------------------- |
| [Item] | [Why it is blocked] | [What needs to happen] |

## 6. Prioritization

Use the following guidelines when prioritizing backlog items:

- **High:** Important for core functionality, security, reliability, or the next milestone.
- **Medium:** Valuable improvements that can be implemented after higher-priority work.
- **Low:** Optional enhancements, convenience features, or ideas without immediate relevance.

Priorities should consider:
- User value
- Technical importance
- Dependencies
- Implementation effort
- Risks and urgency

## 7. Backlog Workflow

Typical lifecycle of a backlog item:

1. Idea – A potential improvement or requirement is identified.
2. Backlog – The item is recorded for future consideration.
3. Analysis – Requirements and technical implications are examined.
4. Ready – The task is sufficiently clear to be planned.
5. Planning – An implementation plan is prepared.
6. Awaiting Approval – The plan is presented to the project owner.
7. Approved – The project owner explicitly authorizes implementation.
8. In Progress – Implementation is underway.
9. Done – Implementation and verification are complete.

The workflow is described in `docs/AI_WORKFLOW.md`; the rules are defined in `AGENTS.md`.

## 8. Approval Policy

Backlog entries are not implementation authorizations.

The AI agent must never start implementation solely because an item exists in this document or has a high priority.

Every task must follow the approval process defined in `AGENTS.md`, section 5.

## 9. Maintenance

- Remove or archive completed items when appropriate.
- Update priorities when project goals change.
- Link backlog items to their corresponding GitHub Issues.
- Move larger initiatives into the project roadmap.
- Avoid duplicating detailed information from GitHub Issues.
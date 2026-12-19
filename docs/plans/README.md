# Approved Plans

> **Template repository:** This template keeps no plan files, so that they are not copied into new projects. Approved plans for changes to the template are put into the pull request description instead (`AGENTS.md`, section 6). Remove this note during project initialization.

This directory contains implementation plans **after** the project owner has approved them (`AGENTS.md`, section 6).

- Before approval, a plan exists only in the conversation or as an issue comment. Do not create files here before approval.
- After approval, the agent stores the plan as the first implementation step and commits it together with the implementation.

## File Names

`YYYY-MM-DD-<topic>.md`, where the date is the approval date, for example `2027-01-15-user-login.md`.

## Required Header

```text
Approval: [who], [date], [approved items, e.g. "all" or "A1–A3, B2"]
Git scope: [branch], [commits/push included?], [pull request included?]
```

Below the header, the plan follows the structure of `.ai/workflows/PLAN.md`. Items that were not approved are marked as such.

Stored plans are a historical record. Do not change them after the implementation is complete; create a new plan instead.

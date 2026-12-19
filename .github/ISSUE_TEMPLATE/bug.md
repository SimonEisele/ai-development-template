---
name: Bug Report
about: Report an unexpected behavior or software defect
title: "[BUG] "
labels: bug
assignees: ""
---

## 1. Bug Description

[Describe the problem clearly and concisely.]

## 2. Expected Behavior

[Describe what should happen.]

## 3. Actual Behavior

[Describe what happens instead.]

## 4. Steps to Reproduce

1. [First step]
2. [Second step]
3. [Third step]

## 5. Environment

| Field                      | Value            |
| -------------------------- | ---------------- |
| Application Version        | [Version]        |
| Operating System           | [OS and version] |
| Browser / Runtime          | [If applicable]  |
| Relevant Hardware          | [If applicable]  |
| Other Relevant Information | [Details]        |

## 6. Error Messages and Logs

[Include relevant error messages, stack traces, console output, or logs.]

Remove passwords, API keys, tokens, personal data, and other sensitive information before sharing logs.

## 7. Frequency and Impact

**Frequency:**
- [ ] Always reproducible
- [ ] Sometimes reproducible
- [ ] Occurred only once
- [ ] Unknown

**Impact:**
- [ ] Critical – Core functionality unavailable
- [ ] High – Important functionality affected
- [ ] Medium – Limited functionality affected
- [ ] Low – Minor issue or cosmetic problem

## 8. Additional Information

**Screenshots / Videos:**

[Attach relevant evidence.]

**Related Issues:**

[References]

**Possible Cause or Workaround:**

[Optional observations.]

---

## AI Agent Instructions

When analyzing this bug:

1. Reproduce the issue if possible.
2. Inspect relevant code, logs, and documentation.
3. Identify the likely root cause.
4. Distinguish confirmed facts from assumptions.
5. Consider possible side effects of a fix.
6. Prepare a concrete fix plan.
7. Define appropriate regression tests.
8. Present the findings and plan for approval.

Do not modify code or configuration before explicit approval.

Do not hide symptoms through superficial workarounds when the underlying cause can be addressed.

Follow `docs/AI_WORKFLOW.md` and `AGENTS.md`.
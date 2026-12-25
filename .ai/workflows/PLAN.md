# Workflow: Analysis and Plan

Use this workflow for every large change as defined in `AGENTS.md`. Analysis and plan are presented together and need a single approval. Do not change any project files until then.

## 1. Analysis

- Clarify the goal, the motivation, the acceptance criteria and what is out of scope.
- Read the affected code, its tests and the relevant ADRs in `docs/decisions/`. Verify documentation against the code.
- Identify affected components, interfaces, dependencies and possible side effects.
- Separate confirmed facts from assumptions. Ask when an open question would change the solution.

## 2. Plan

- Choose the simplest approach that fits the existing architecture. Compare alternatives briefly if there are several reasonable ones.
- Break the work into concrete, ordered steps. Avoid vague steps such as "improve the code".
- List every file you expect to change.
- Define how each result will be verified, including regression tests.

## 3. Output

Present the result in this structure. Leave out sections that do not apply.

1. **Goal:** what should be achieved and why.
2. **Findings:** how it works today and what matters for the change.
3. **Approach:** the recommended solution and the reasons for it.
4. **Steps:** numbered, so that single steps can be approved.
5. **Files:**

   | File        | Operation                | Change        |
   | ----------- | ------------------------ | ------------- |
   | [File path] | Create / Modify / Delete | [Description] |

6. **Risks:** possible regressions, dependencies and how they are handled.
7. **Tests:** what is checked, how, and the expected result.
8. **Documentation:** affected documents and ADRs.
9. **Out of scope:** what is deliberately not included.
10. **Open questions:** decisions the project owner still has to make.

## 4. After Approval

- Implement only the approved steps on a task branch.
- If the plan no longer fits, stop, explain why and present an updated plan.
- Check the result with `.ai/workflows/REVIEW.md`.

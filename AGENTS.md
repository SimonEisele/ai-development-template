# Agent Rules

## Project
- Purpose: [one sentence]
- Stack: [languages, frameworks]
- Structure: [main folders]
- Production: [what gets deployed, how, from which branch]

## Commands
- Setup: `[command]`
- Run: `[command]`
- Test: `[command]`
- Lint / build: `[command]`

## Hard constraints
These apply to every task. No plan or approval overrides them; only the project
owner can change this section. If a task would touch one, stop and explain.
- Never commit secrets or credentials.
- [project-specific, e.g. never trade with real money, never write to the
  production database]

## Approval
**Small** – fixes, text, styling, tests, docs with a limited, easily
reversible effect: implement directly on a branch, then report.

**Large** – present a plan (`.ai/workflows/PLAN.md`) and wait for a clear yes:
- new features or changes across several modules
- database schema, migrations, data deletion
- authentication, permissions, secrets
- deployment, CI, infrastructure
- new, removed or upgraded dependencies
- public interfaces, architecture, larger refactoring

If unsure, treat it as large. If a small task grows, stop and plan.

## Working rules
- Read the affected code first; it outranks the documentation.
- Follow existing patterns. No unrelated changes; report them separately.
- Ask when a missing requirement would change the solution.
- Behaviour changes need a test. Bug fixes need a regression test.
- Never weaken a test to make it pass.

## Git
- Never work directly on `main`. Use `feat/`, `fix/` or `chore/` branches.
- Commits on the task branch are allowed. Push and open PRs only when asked.
- Never merge, force-push or discard changes you did not make.

## Done
Run the tests and lint, review the full diff, update affected docs. Then report
briefly: what changed, which checks ran with what result, what is still open.

## Read when relevant
- Architecture: `docs/ARCHITECTURE.md`
- Code standards: `docs/DEVELOPMENT_GUIDELINES.md`
- Past decisions: `docs/decisions/`

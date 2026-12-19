# Project Brief: [PROJECT NAME]

> Filled in by the project owner **before** project initialization. Provide it to the agent in the conversation or as a GitHub issue. The agent uses it in step I2 of `.ai/workflows/INITIALIZE_PROJECT.md`.
>
> Write "unknown" or "to be decided" where you do not know an answer yet. The agent will list these as open questions instead of guessing.

## 1. Goal

[What should the project achieve, in two or three sentences?]

## 2. Non-Goals

[What should the project explicitly not do, at least for now?]

- [Non-goal]

## 3. Users and Use Cases

[Who uses the software, and for what?]

- [Use case]

## 4. Technology

| Area                 | Choice                        |
| -------------------- | ----------------------------- |
| Programming language | [e.g. Python 3.12 / unknown]  |
| Frameworks           | [e.g. FastAPI / none]         |
| Data storage         | [e.g. SQLite / none]          |
| Target platform      | [e.g. Windows, Linux, web]    |
| Deployment           | [e.g. local only / server]    |
| External services    | [APIs, brokers, hardware]     |

## 5. Execution Environments

[Where can which parts run? The agent's environment (often a Linux container in the cloud) cannot run everything.]

| Part / check            | Agent environment | Owner's machine | Notes                          |
| ----------------------- | ----------------- | --------------- | ------------------------------ |
| [e.g. unit tests]       | [yes / no]        | [yes / no]      |                                |
| [e.g. broker interface] | [no]              | [yes, Windows]  | [e.g. platform-bound library]  |

## 6. Hard Constraints / Safety Rules

[Things that must never happen, regardless of any plan or approval. They will be copied to `docs/PROJECT_OVERVIEW.md`.]

- [e.g. Never trade with real money; only use demo accounts.]
- [e.g. Never commit credentials.]

## 7. Languages

| Purpose                              | Language               |
| ------------------------------------ | ---------------------- |
| Communication with the owner         | [e.g. German]          |
| Documentation in `docs/`             | [e.g. English]         |
| Code, identifiers and comments       | [e.g. English]         |
| Commit messages and pull requests    | [e.g. English]         |

## 8. Existing Material

[Existing code, repositories, documents or designs the agent should know about.]

## 9. Priorities and First Milestone

[What should be done first? What does "first usable version" mean?]

## 10. Open Questions

- [Question]

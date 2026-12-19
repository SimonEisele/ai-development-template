# Plan: Template verbessern (12 Beobachtungen aus dem Praxistest)

```text
Approval: Simon (project owner), 2026-12-19, all items ("Alles freigegeben für PR")
Decision B1: plan files only after approval (chosen 2026-12-19)
Git scope: claude/project-thread-zsx6be, commits and push included, pull request included, no merge
```

Original: Claude Doc "Plan v2: Template verbessern (alle 12 Beobachtungen)". This file is the approved version, stored according to item B1.

## 1. Ziel

Die 12 Beobachtungen aus dem Test des Templates in einem anderen Projekt beheben: Redundanz abbauen, Freigabe- und Git-Regeln für die Praxis klären (inklusive Cloud-Sessions), und den Projektstart strukturieren.

## 2. Ansatz

Drei Pakete in der Reihenfolge A → B → C. A räumt zuerst auf, damit B und C ihre neuen Regeln nur an einer Stelle eintragen.

## 3. Planpunkte

### Paket A: Regelstruktur (Beobachtungen 1, 2)

- **A1** AGENTS.md wird die einzige Quelle für alle Regeln.
- **A2** CLAUDE.md schrumpft auf Import `@AGENTS.md`, Klartext-Hinweis und Claude-spezifische Ergänzungen.
- **A3** docs/AI_WORKFLOW.md wird zur Prozessübersicht (Phasentabelle, Lifecycle, grössere Aufgaben).
- **A4** .ai/README.md wird zum reinen Verzeichnis; Leseordnung linear.
- **A5** .ai/workflows/*: Wiederholungen durch Verweise ersetzen; Planstruktur nur in PLAN.md, Abschlussbericht nur in IMPLEMENT.md.
- **A6** INITIALIZE_PROJECT.md: «Schritt I1–I7» statt «Phase 1–7».
- **A7** Issue-Templates: Block «AI Agent Instructions» kürzen.

### Paket B: Freigabe und Git (Beobachtungen 3, 4, 8, 9, 11)

- **B1** Plan-Ablage: vor der Freigabe nur Chat oder Issue-Kommentar, danach `docs/plans/` mit Freigabevermerk. ADR-Dateien ebenfalls erst nach der Freigabe.
- **B2** Git-Umfang im Plan: Branch, Commits/Push, PR. Planfreigabe deckt diese ab; Merge immer separat; Hinweis für flüchtige Umgebungen.
- **B3** Nummerierte Planpunkte und Teilfreigaben («Freigegeben: A1–A3, B2»).
- **B4** Abhängigkeiten: Deklarieren vs. Installieren.
- **B5** Nach aussen sichtbare GitHub-Aktionen brauchen Freigabe.
- **B6** PR-Template: Abschnitt «Approved Plan».

### Paket C: Projektstart (Beobachtungen 5, 6, 7, 10, 12)

- **C1** Neue Vorlage `.ai/templates/PROJECT_BRIEF.md`.
- **C2** Abschnitt «Languages» in DEVELOPMENT_GUIDELINES.md; Abfrage in INITIALIZE_PROJECT.md.
- **C3** Abschnitt «Hard Constraints / Safety Rules» in PROJECT_OVERVIEW.md, Vorrang in AGENTS.md.
- **C4** README.md: `src/`, `tests/`, `docs/modules/` als optional kennzeichnen; INITIALIZE_PROJECT.md nennt `docs/modules/`.
- **C5** Abschnitt «Execution Environments» in DEVELOPMENT_GUIDELINES.md; Teststrategie nennt die Umgebung; Status «Not executed (environment)».

## 4. Betroffene Dateien

| Datei | Punkte |
|---|---|
| AGENTS.md | A1, B1–B5, C3 |
| CLAUDE.md | A2 |
| docs/AI_WORKFLOW.md | A3 |
| .ai/README.md | A4 |
| .ai/workflows/ANALYZE.md, IMPLEMENT.md, REVIEW.md | A5 |
| .ai/workflows/PLAN.md | A5, B1–B3, C5 |
| .ai/workflows/INITIALIZE_PROJECT.md | A5, A6, C1, C2, C4 |
| .github/ISSUE_TEMPLATE/bug.md, feature.md, improvement.md | A7 |
| .ai/templates/TASK_TEMPLATE.md | B1 |
| .github/PULL_REQUEST_TEMPLATE.md | B6 |
| docs/DEVELOPMENT_GUIDELINES.md | B4, C2, C5 |
| docs/PROJECT_OVERVIEW.md | C3 |
| README.md | C4 |
| Neu: .ai/templates/PROJECT_BRIEF.md | C1 |
| Neu: docs/plans/README.md | B1 |

## 5. Risiken

- Regelverlust beim Kürzen: Prüfliste aller MUST/NEVER-Regeln vor und nach der Änderung.
- `@AGENTS.md` wirkt nur in Claude Code; CLAUDE.md behält einen Klartext-Hinweis.
- Gelockerte Git-Regel: begrenzt auf den im Plan genannten Branch; Merge und Force-Push bleiben gesperrt.
- Bestehende Projekte übernehmen die Änderungen nicht automatisch (nicht Teil dieses Plans).

## 6. Prüfung

Keine automatischen Tests im Repo. Regel-Prüfliste, `grep` auf tote Verweise und alte Abschnittsnummern, Diff-Review, Sichtkontrolle der Markdown-Tabellen.

## 7. Umfang

Enthalten: alle 12 Beobachtungen. Nicht enthalten: Anpassung bestehender Projekte, neue Workflows, CI.

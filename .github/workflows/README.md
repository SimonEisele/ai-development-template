# GitHub Actions Workflows

## Purpose

This directory contains automated GitHub Actions workflows for the repository.

Workflows are used to automate recurring development tasks such as:

- Code quality checks
- Automated testing
- Build verification
- Pull Request validation
- Release automation

## General Principles

1. Automated checks should be reproducible.
2. Workflows should only execute relevant checks.
3. Failed checks must be investigated before merging.
4. Workflows must not silently modify project files.
5. Secrets must be managed through GitHub Secrets or appropriate secure mechanisms.
6. Workflows should use explicitly defined permissions.
7. Third-party actions should be used carefully and pinned to trusted versions or commit SHAs where appropriate.

## Project-Specific Configuration

The actual checks depend on the project's technology stack.

Examples:

- JavaScript / TypeScript: linting, tests, build
- Python: linting, type checking, tests
- .NET: build, tests
- General software: project-specific validation scripts

Do not introduce technology-specific assumptions into the universal template.

## AI Agent Instructions

Before modifying GitHub Actions workflows:

1. Inspect the existing workflows.
2. Understand their triggers, permissions, and side effects.
3. Identify required secrets and dependencies.
4. Explain proposed changes.
5. Obtain explicit approval before implementation.

Workflow changes must be reviewed carefully because they can execute code automatically in the repository.
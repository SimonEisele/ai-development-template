# Architecture

## 1. Purpose

This document describes the technical architecture of the project.

It serves as the central reference for:
- Understanding the overall system structure
- Understanding relationships between components
- Identifying interfaces and dependencies
- Making consistent technical decisions
- Planning and reviewing architectural changes

The architecture must reflect the actual implementation, not an assumed or outdated design.

## 2. Architecture Overview

### System Description

[Describe the overall technical structure of the system.]

### Architecture Diagram

[Add a diagram showing the main components and their relationships.]

Recommended formats:
- Mermaid diagrams
- Draw.io diagrams
- Other suitable architecture diagrams

### Architecture Style

[Describe the architectural approach, for example:]

- Monolithic application
- Modular monolith
- Client-server architecture
- Microservices
- Event-driven architecture
- Embedded system
- Hybrid architecture

## 3. System Context

### External Systems

| System     | Purpose   | Interface           | Dependency          |
| ---------- | --------- | ------------------- | ------------------- |
| [System 1] | [Purpose] | [API/Protocol/etc.] | [Required/Optional] |
| [System 2] | [Purpose] | [API/Protocol/etc.] | [Required/Optional] |

### Users and External Actors

[Describe how users or external systems interact with the application.]

## 4. Components and Modules

| Component     | Responsibility | Dependencies   |
| ------------- | -------------- | -------------- |
| [Component 1] | [Description]  | [Dependencies] |
| [Component 2] | [Description]  | [Dependencies] |
| [Component 3] | [Description]  | [Dependencies] |

### Component Responsibilities

For each major component, document:

- Its main responsibility
- Its public interfaces
- Its dependencies
- Its interaction with other components
- Important implementation details

Components should have clearly defined responsibilities and avoid unnecessary coupling.

## 5. Data Architecture

### Data Storage

| Data Store                | Purpose       | Technology   |
| ------------------------- | ------------- | ------------ |
| [Database / File Storage] | [Description] | [Technology] |

### Data Flow

[Describe how data enters, moves through, and leaves the system.]

### Data Models

[Document important entities, data structures, relationships, and validation rules.]

## 6. Interfaces and Communication

Document important interfaces between components and external systems.

| Interface     | Source        | Target        | Protocol / Format |
| ------------- | ------------- | ------------- | ----------------- |
| [Interface 1] | [Component A] | [Component B] | [Protocol]        |
| [Interface 2] | [System A]    | [System B]    | [Protocol]        |

Include relevant details such as:
- API endpoints
- Communication protocols
- Message formats
- Authentication
- Error handling
- Versioning

## 7. Security Architecture

Document relevant security concepts:

- Authentication
- Authorization and access control
- Data protection
- Secret and credential management
- Input validation
- Network security
- Logging and audit requirements

Never document actual passwords, API keys, tokens, or other secrets in this file.

## 8. Deployment and Runtime

### Deployment Environment

[Describe where and how the application runs.]

### Infrastructure

[Document relevant servers, devices, containers, cloud services, or hardware.]

### Build and Deployment Process

[Describe how the application is built, tested, and deployed.]

### Runtime Dependencies

[List important dependencies required during operation.]

## 9. Technical Constraints

Document architectural limitations and requirements:

- Performance requirements
- Scalability requirements
- Hardware limitations
- Platform compatibility
- Availability and reliability
- External dependencies
- Regulatory or organizational constraints

## 10. Architecture Principles

The following principles should guide architectural decisions:

1. Prefer simple and understandable solutions.
2. Keep components modular and responsibilities clearly separated.
3. Avoid unnecessary dependencies and coupling.
4. Reuse existing project patterns where appropriate.
5. Make interfaces explicit and predictable.
6. Consider security, reliability, and maintainability.
7. Avoid introducing architectural complexity without a clear benefit.
8. Document significant architectural decisions.

## 11. Architectural Decisions

Significant architecture decisions must be documented as Architecture Decision Records (ADRs).

ADRs are stored in:

`docs/decisions/`

Each decision should include:
- Context and problem
- Considered alternatives
- Chosen solution
- Reasons for the decision
- Consequences and trade-offs

See `.ai/templates/ADR_TEMPLATE.md`.

## 12. Architecture Change Policy

Before making significant architectural changes, the AI agent must:

1. Analyze the existing architecture.
2. Identify affected components and dependencies.
3. Explain the proposed change and its consequences.
4. Present alternatives where appropriate.
5. Create an implementation plan.
6. Wait for explicit approval.

The architecture document must be updated after approved architectural changes have been implemented and verified.

## 13. Maintenance

Keep this document synchronized with the actual software architecture.

Do not document planned architecture as if it were already implemented.

Clearly distinguish between:
- Current architecture
- Planned architecture
- Deprecated components
- Open architectural questions
# Architecture & Design Specification: <Feature / Project Title>

- **Feature Slug**: `<feature-slug>`
- **Owner**: `sw-designer`
- **Status**: `Draft` <!-- Draft | In Review | Approved -->
- **Version**: `0.1`
- **Last Updated**: `YYYY-MM-DD`
- **Upstream Spec**: [01-requirements.md](./01-requirements.md)

---

## 1. Design Overview

<3–5 sentences summarizing the architectural approach and how it fits into the existing codebase.>

---

## 2. Requirements Traceability Matrix

| Req ID | Priority | Design Component / Mechanism | Verification Approach |
| :--- | :--- | :--- | :--- |
| `FR-001` | `Must` | `<Module / Interface>` | Unit + integration test |
| `NFR-001` | `Must` | `<Mechanism / Constraint>` | Benchmark / review |

---

## 3. System Architecture

### Component Diagram

```mermaid
flowchart TD
    Client["Caller / UI / CLI"] --> API["Interface / Entrypoint"]
    API --> Core["Core Service / Logic"]
    Core --> Store["Storage / External Dependency"]
```

### Key Sequence Flow

```mermaid
sequenceDiagram
    participant Caller
    participant Service
    participant Dependency
    Caller->>Service: Request
    Service->>Dependency: Operation
    alt Success
        Dependency-->>Service: Result
        Service-->>Caller: Response
    else Failure
        Dependency-->>Service: Error
        Service-->>Caller: Mapped Error
    end
```

---

## 4. Architecture Decision Records (ADRs)

### ADR-001: <Decision Title>
- **Context**: <Why this decision is needed.>
- **Options Considered**:
  1. **Option A**: <Summary> — *Pros*: ... | *Cons*: ...
  2. **Option B**: <Summary> — *Pros*: ... | *Cons*: ...
- **Decision**: <Chosen option and clear rationale.>
- **Consequences**: <Trade-offs, risks, or follow-up constraints accepted.>

---

## 5. Detailed Design

### 5.1 Module & File Breakdown

| File / Module Path | Action | Responsibility | Dependencies |
| :--- | :--- | :--- | :--- |
| `<path/to/module>` | Create / Modify | <Single clear responsibility> | `<Upstream modules>` |

### 5.2 Interfaces, Contracts & Data Models

<Define exact public function signatures, API endpoints, payloads, types, or schemas.>

### 5.3 Error Handling, Edge Cases & Observability

- **Validation & Input Boundaries**: <Where and how inputs are validated>
- **Failure Modes & Recovery**: <Timeouts, retries, idempotency, graceful degradation>
- **Logging / Metrics / Tracing**: <Structured events or signals to emit>

### 5.4 Security & NFR Realization

- <Concrete controls addressing security, privacy, performance, and reliability NFRs>

### 5.5 Migration & Rollout Considerations (Optional)

- <Backward compatibility, data/config migrations, or feature flags. Remove if N/A.>

---

## 6. Implementation Plan

Ordered tasks for **SW Implementer (`sw-implementer`)**:

| Task ID | Description | Target Files | Depends On | Traces To |
| :--- | :--- | :--- | :--- | :--- |
| `TASK-001` | <Concrete buildable step> | `<file paths>` | — | `FR-001` |
| `TASK-002` | <Next step> | `<file paths>` | `TASK-001` | `FR-001`, `NFR-001` |

---

## 7. Open Design Questions / Assumptions

- [ ] `<Any unresolved technical question or assumption>`

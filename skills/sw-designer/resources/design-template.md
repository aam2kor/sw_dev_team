# Architecture & Design Specification: <Feature / Project Title>

- **Feature Slug**: `<feature-slug>`
- **Owner**: `sw-designer`
- **Status**: `Draft` <!-- Draft | In Review | Approved -->
- **Version**: `0.1`
- **Last Updated**: `YYYY-MM-DD`
- **Upstream Spec**: [01-requirements.md](./01-requirements.md)

---

## 1. Design Overview

<3–5 sentences summarizing the architectural approach, how it decomposes the feature, and how it fits into the existing codebase for incremental evolution.>

---

## 2. Functional Decomposition (`FR`/`NFR` → `SF-xxx`)

Granular breakdown of the requested feature into cohesive sub-functionalities:

| Sub-Func ID | Parent Req (`FR`/`NFR`) | Name | Granular Responsibility | Inputs → Outputs |
| :--- | :--- | :--- | :--- | :--- |
| `SF-001` | `FR-001` | `<Sub-functionality name>` | <What this sub-functionality does> | `<Input>` → `<Output>` |
| `SF-002` | `FR-001`, `NFR-001` | `<Sub-functionality name>` | <What this sub-functionality does> | `<Input>` → `<Output>` |

---

## 3. Concept Selection & Mapping (`SF-xxx` → Concept)

Technical concepts/patterns selected to realize each sub-functionality:

| Sub-Func ID | Concepts Evaluated | Selected Concept | Rationale & Maintainability Impact | ADR |
| :--- | :--- | :--- | :--- | :---: |
| `SF-001` | `<Concept A>` vs. `<Concept B>` | `<Chosen Concept>` | <Why chosen; how it supports future increments> | `ADR-001` |
| `SF-002` | `<Concept C>` vs. `<Concept D>` | `<Chosen Concept>` | <Why chosen; change isolation / low coupling> | `ADR-002` |

---

## 4. Technology Stack & Toolchain

<!-- For greenfield projects/services, specify every chosen tool and version target. For brownfield repos, note existing stack and highlight any new additions. -->

| Layer / Tool | Choice & Version | Status (`Existing` / `New`) | Rationale / ADR |
| :--- | :--- | :---: | :--- |
| Language & Runtime | `<e.g., Rust 1.82 / Python 3.12 / TypeScript 5.x>` | `New` | `ADR-001` |
| Framework / Key Libraries | `<e.g., FastAPI / Axum / React>` | `New` | `ADR-001` |
| Compiler / Build System | `<e.g., Cargo / CMake / Vite / Bazel>` | `New` | — |
| Package / Dependency Manager | `<e.g., uv / npm / Cargo>` | `New` | — |
| Linter / Formatter / Type Check | `<e.g., ruff + mypy / clippy + rustfmt / eslint>` | `New` | — |
| Test Framework | `<e.g., pytest / vitest / cargo test>` | `New` | — |

---

## 5. Component & Sub-Component Architecture (`SF-xxx` → `COMP-xxx`)

### 5.1 Component & Sub-Component Breakdown

| Comp ID | Component / Sub-Component | Fulfilled `SF-xxx` | Action (`Create`/`Modify`) | Target File / Module Path | Single Responsibility | Depends On |
| :--- | :--- | :--- | :---: | :--- | :--- | :--- |
| `COMP-001` | `<Component Name>` | `SF-001` | Create | `<path/to/module>` | <Cohesive responsibility> | — |
| `COMP-001.1` | `<Sub-Component Name>` | `SF-002` | Create | `<path/to/submodule>` | <Focused sub-responsibility> | `COMP-001` |

### 5.2 Requirements-to-Component Traceability Matrix

| Req ID | Priority | Sub-Functionalities (`SF-xxx`) | Components (`COMP-xxx`) | Verification Approach |
| :--- | :---: | :--- | :--- | :--- |
| `FR-001` | `Must` | `SF-001`, `SF-002` | `COMP-001`, `COMP-001.1` | Unit + black-box acceptance test |
| `NFR-001` | `Must` | `SF-002` | `COMP-001.1` | Benchmark / review |

### 5.3 Component Diagram

```mermaid
flowchart TD
    Client["Caller / UI / CLI"] --> COMP001["COMP-001: Interface / Entrypoint"]
    COMP001 --> COMP001_1["COMP-001.1: Core Logic"]
    COMP001_1 --> Store["COMP-002: Storage / External Adapter"]
```

### 5.4 Key Sequence Flow

```mermaid
sequenceDiagram
    participant Caller
    participant COMP001 as COMP-001
    participant COMP001_1 as COMP-001.1
    Caller->>COMP001: Request
    COMP001->>COMP001_1: Operation
    alt Success
        COMP001_1-->>COMP001: Result
        COMP001-->>Caller: Response
    else Failure
        COMP001_1-->>COMP001: Error
        COMP001-->>Caller: Mapped Error
    end
```

---

## 6. Architecture & Concept Decision Records (ADRs)

### ADR-001: <Decision Title>
- **Context**: <Why this decision is needed and which `SF-xxx` / `NFR-xxx` it affects.>
- **Options Considered**:
  1. **Option A**: <Summary> — *Pros*: ... | *Cons*: ... | *Maintainability*: ...
  2. **Option B**: <Summary> — *Pros*: ... | *Cons*: ... | *Maintainability*: ...
- **Decision**: <Chosen option and clear rationale.>
- **Consequences**: <Trade-offs, risks, or follow-up constraints accepted.>

---

## 7. Detailed Design

### 7.1 Interfaces, Contracts & Data Models

<Define exact public function signatures, API endpoints, payloads, types, or schemas for each `COMP-xxx`.>

### 7.2 Maintainability & Incremental Evolution Plan

- **Incremental Extensibility (Open/Closed)**: <How future features or variants plug in by adding/extending sub-components rather than modifying stable core logic>
- **Change Isolation (Blast Radius)**: <Which boundaries isolate volatile requirements, third-party APIs, or storage backends>
- **Extension Points & Seams**: <Explicit interfaces/abstractions reserved for likely next increments — without speculative bloat (YAGNI)>
- **Coupling, Cohesion & Testability Rules**: <Allowed dependency directions, pure logic vs. I/O separation, and how components stay independently testable>

### 7.3 Error Handling, Edge Cases & Observability

- **Validation & Input Boundaries**: <Where and how inputs are validated>
- **Failure Modes & Recovery**: <Timeouts, retries, idempotency, graceful degradation>
- **Logging / Metrics / Tracing**: <Structured events or signals to emit>

### 7.4 Security & NFR Realization

- <Concrete controls addressing security, privacy, performance, and reliability NFRs>

### 7.5 Migration & Rollout Considerations (Optional)

- <Backward compatibility, data/config migrations, or feature flags. Remove if N/A.>

---

## 8. Implementation Plan

Ordered tasks for **SW Implementer (`sw-implementer`)**:

| Task ID | Description | Component (`COMP-xxx`) | Target Files | Depends On | Traces To (`SF`/`FR`/`NFR`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `TASK-001` | <Concrete buildable step> | `COMP-001` | `<file paths>` | — | `SF-001`, `FR-001` |
| `TASK-002` | <Next step> | `COMP-001.1` | `<file paths>` | `TASK-001` | `SF-002`, `FR-001`, `NFR-001` |

---

## 9. Open Design Questions / Assumptions

- [ ] `<Any unresolved technical question or assumption>`

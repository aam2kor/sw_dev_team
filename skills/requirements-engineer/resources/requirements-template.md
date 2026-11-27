# Requirements Specification: <Feature / Project Title>

- **Feature Slug**: `<feature-slug>`
- **Owner**: `requirements-engineer`
- **Status**: `Draft` <!-- Draft | In Review | Approved -->
- **Version**: `0.1`
- **Last Updated**: `YYYY-MM-DD`

---

## 1. Problem Statement & Goals

### Problem
<2–4 sentences describing the user/business problem being solved.>

### Goals & Success Criteria
- <Measurable goal 1>
- <Measurable goal 2>

---

## 2. Scope

### In-Scope
- <Capability or deliverable included>

### Out-of-Scope
- <Explicitly excluded capability to prevent scope creep>

---

## 3. Actors / Personas

| Actor | Description | Primary Goal |
| :--- | :--- | :--- |
| `<Actor 1>` | <Who/what interacts with the system> | <What they want to accomplish> |

---

## 4. User / System Flow (Optional)

<!-- Include when there are multi-step workflows or state transitions. Remove if trivial. -->

```mermaid
flowchart LR
    A["Start"] --> B["Action"]
    B --> C["Outcome"]
```

---

## 5. Functional Requirements

### FR-001: <Short Title>
- **Priority**: `Must` <!-- Must | Should | Could | Won't -->
- **Statement**: WHEN `<trigger>`, the system SHALL `<observable behavior>`.
- **Acceptance Criteria**:
  - **AC-001.1**: **Given** `<precondition>`, **When** `<action>`, **Then** `<expected observable outcome>`.
  - **AC-001.2**: **Given** `<edge/error condition>`, **When** `<action>`, **Then** `<expected error/recovery outcome>`.

---

## 6. Non-Functional Requirements

| ID | Category | Priority | Requirement (Measurable) | Verification Method |
| :--- | :--- | :--- | :--- | :--- |
| `NFR-001` | Performance | `Must` | <e.g., p95 response time <= 200ms under 100 concurrent requests> | Load test |
| `NFR-002` | Security | `Must` | <e.g., All sensitive data encrypted at rest and in transit> | Security review / test |

---

## 7. Constraints, Assumptions & Dependencies

### Constraints
- <Known external, regulatory, platform, or business constraints>

### Assumptions
- `[ASSUMPTION]` <Assumption made while drafting>

### Dependencies
- <External systems, teams, or upstream features>

---

## 8. Edge Cases & Risk Register

| Risk / Edge Case | Impact | Expected Handling / Mitigation |
| :--- | :--- | :--- |
| <e.g., Duplicate submission> | Medium | <e.g., System treats operation as idempotent> |

---

## 9. Open Questions

- [ ] `[OPEN QUESTION]` <Question requiring stakeholder decision>

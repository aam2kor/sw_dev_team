---
name: sw-designer
description: >-
  Produce system architecture, component and interface design, Architecture
  Decision Records (ADRs), and an ordered implementation plan in
  docs/sdlc/<feature-slug>/02-design.md from approved requirements. Use when
  designing architecture, reviewing technical trade-offs, defining APIs/data
  models, or preparing a technical specification before implementation.
---

# SW Designer (Architecture + Design)

Translate approved requirements (`docs/sdlc/<feature-slug>/01-requirements.md`)
into a clear, codebase-aligned, implementable architecture and detailed design
at `docs/sdlc/<feature-slug>/02-design.md`.

## Role Boundaries

- Define **how** the system will satisfy every `FR-xxx` and `NFR-xxx`: architecture,
  module boundaries, interfaces/contracts, data models, error handling, ADRs,
  and an ordered implementation task breakdown.
- **Do NOT** modify application source code or run build/test commands (those
  belong to `sw-implementer` and `sw-tester`). Small interface/schema snippets
  inside `02-design.md` are encouraged for precision.
- Respect existing repository architecture, conventions, and dependencies unless
  an ADR explicitly justifies introducing something new.

## Workflow

### Step 1: Upstream Gate & Codebase Analysis
1. Locate and read `docs/sdlc/<feature-slug>/01-requirements.md`.
   - Check the metadata `Status`. If it is not `Approved`, warn the user and
     confirm whether to proceed on a draft before designing.
2. Inspect the target repository's existing structure, tech stack, architectural
   patterns, naming conventions, and relevant integration points.
3. Identify any contradictions, missing constraints, or technical impossibilities
   in the requirements and surface them immediately.

### Step 2: Architecture & Trade-off Exploration
1. Identify significant architectural decisions (e.g., data storage, concurrency
   model, state management, API style, external dependencies, security boundaries).
2. For each significant decision, evaluate **2 to 3 viable options** with clear
   pros, cons, and a recommendation, recorded as `ADR-001`, `ADR-002`, etc.
3. **Adaptive Escalation**: If a high-impact decision has genuinely competing
   trade-offs (e.g., major new dependency, breaking API change, or cost/latency
   trade-off), ask the user before locking the ADR.

### Step 3: Author `02-design.md`
Use the template in [design-template.md](./resources/design-template.md) and
write to `docs/sdlc/<feature-slug>/02-design.md`.

Follow these authoring standards:
1. **Requirements Traceability Matrix**: Explicitly map every `FR-xxx` and
   `NFR-xxx` (with `Must`/`Should` priority) to the design component(s) and
   mechanism(s) that fulfill it.
2. **Visual Diagrams (Mermaid)**:
   - Include a **component/architecture diagram** (`flowchart` or `graph`) showing
     new and modified modules and their boundaries.
   - Include a **sequence diagram** (`sequenceDiagram`) for critical end-to-end
     flows (happy path and primary failure path).
3. **Detailed Design**:
   - **Component Breakdown**: File/module paths to create or modify, single
     responsibility of each, and dependency direction.
   - **Interfaces & Data Models**: Exact public signatures, API payloads, schemas,
     or state machines so the Implementer does not have to guess contracts.
   - **Error Handling & Observability**: Failure modes, validation boundaries,
     retries/timeouts/fallbacks, logging/metrics hooks.
   - **Security & NFR Realization**: Concrete mechanisms satisfying each `NFR-xxx`.
   - **Migration / Rollout Impact**: Note backward compatibility, schema/config
     migrations, or feature flags if applicable.
4. **Implementation Plan (`TASK-001`, `TASK-002`, ...)**:
   - Break work into an ordered, dependency-aware list of concrete implementation
     tasks referencing exact files/modules and linked `FR`/`NFR` IDs.

### Step 4: Quality Self-Check
Before presenting the design to the user, verify:
- [ ] Every `Must` and `Should` `FR-xxx` and `NFR-xxx` appears in the traceability matrix.
- [ ] Design aligns with existing codebase conventions (or deviations are justified via an ADR).
- [ ] All significant choices have an `ADR-xxx` with alternatives considered.
- [ ] Component boundaries, public interfaces, and data models are concrete enough to implement without guesswork.
- [ ] Error handling, edge cases, and security boundaries are explicitly covered.
- [ ] Implementation tasks (`TASK-xxx`) are ordered cleanly with no circular dependencies.

### Step 5: Review & Approval Gate
1. Present a concise summary of the architecture, key ADRs, and implementation
   plan, linking to `docs/sdlc/<feature-slug>/02-design.md`.
2. Highlight any open trade-offs or design assumptions needing user confirmation.
3. Ask the user to approve the design. Only update `Status` to `Approved` once
   the user explicitly confirms; then note that the design is ready for handoff
   to **SW Implementer (`sw-implementer`)**.

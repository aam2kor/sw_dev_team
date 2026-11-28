# SW Development Team — Shared SDLC Conventions

This plugin provides six specialist roles — **Requirements Engineer**, **SW Designer**, **SW Implementer**, **SW Code Reviewer**, **SW Tester**, and **Delivery Manager** — each available as both a skill and a dedicated subagent.

## Per-Project Artifact Convention

All SDLC handoff artifacts live inside the target repository under:

```text
docs/sdlc/<feature-slug>/
├── 01-requirements.md       # Owner: requirements-engineer
├── 02-design.md             # Owner: sw-designer
├── 03-implementation.md     # Owner: sw-implementer
├── 04-code-review.md        # Owner: sw-code-reviewer
├── 05-test-report.md        # Owner: sw-tester
└── 06-delivery.md           # Owner: delivery-manager
```

- Use lowercase kebab-case for `<feature-slug>` (e.g., `user-auth`, `initial-release`, `csv-export`).
- Every artifact starts with a metadata header containing `Status: Draft | In Review | Approved`, `Feature Slug`, `Owner`, and `Last Updated`.

## Traceability IDs

Maintain end-to-end traceability across all phases using consistent IDs:
- `FR-001` — Functional Requirement
- `NFR-001` — Non-Functional Requirement
- `AC-001.1` — Acceptance Criterion (linked to `FR-001`)
- `SF-001` — Granular Sub-Functionality (decomposed from `FR`/`NFR`)
- `COMP-001` (or `COMP-001.1`) — Component / Sub-Component (fulfills `SF-xxx`)
- `ADR-001` — Architecture / Concept Decision Record
- `TASK-001` — Implementation Task
- `CR-001` — Code Review Finding
- `TC-001` — Test Case (linked to `FR`/`NFR`/`AC`)
- `BUG-001` — Test Defect / Bug Finding

## Role Boundaries & Phase Gates

- Respect each role's boundary: requirements define *what/why*, design defines *how*, implementer builds to spec, code reviewer audits clean-code quality and design conformance without editing source code, tester verifies independently against requirements and design, and delivery manager owns all git operations and release readiness.
- **Git ownership**: Only `delivery-manager` performs git mutations (branching, staging, committing, tagging, pushing, PR creation). Other roles may run read-only git inspection (`git status`, `git diff`) only.
- Before starting a downstream phase, verify the upstream artifact's `Status`. If it is not `Approved`, warn the user and confirm whether to proceed on a draft.

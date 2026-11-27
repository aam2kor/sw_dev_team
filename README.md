# SW Development Team (`sw-dev-team`)

A stack-agnostic Antigravity global plugin providing a 6-role software development team, each backed by both a **Skill** and a dedicated **Subagent**, with standardized per-project handoff artifacts under `docs/sdlc/<feature-slug>/`.

## Team Roles

| # | Role | Skill & Subagent | Artifact | Key Responsibility |
| :-: | :--- | :--- | :--- | :--- |
| 1 | **Requirements Engineer** | `requirements-engineer` | `01-requirements.md` | EARS `FR-xxx`, Given/When/Then `AC-xxx`, measurable `NFR-xxx`, MoSCoW priorities |
| 2 | **SW Designer** | `sw-designer` | `02-design.md` | Architecture diagrams, `ADR-xxx`, interfaces/data models, ordered `TASK-xxx` plan |
| 3 | **SW Implementer** | `sw-implementer` | `03-implementation.md` | Idiomatic code to spec, developer unit tests, build/lint verification (no git mutations) |
| 4 | **SW Code Reviewer** | `sw-code-reviewer` | `04-code-review.md` | Independent clean-code / SOLID / design audit (read-only on source code) |
| 5 | **SW Tester** | `sw-tester` | `05-test-report.md` | Independent acceptance/integration/edge-case tests (`TC-xxx`) & defect reports (`BUG-xxx`) |
| 6 | **Delivery Manager** | `delivery-manager` | `06-delivery.md` | End-to-end gate audit, release notes, rollout/rollback plan, sole owner of git operations |
| — | **Orchestrator** | `sw-dev-team` | Coordinates all 6 | Runs the full pipeline end-to-end with review/test loops and human approval gates |

## Usage

- **End-to-end**: *"Use the `sw-dev-team` skill to build `<feature>`."*
- **Single role**: *"Act as the `requirements-engineer` and spec out `<feature>`"* or *"Delegate to `sw-code-reviewer` to review the current changes."*

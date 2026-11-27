# Delivery & Release Package: <Feature / Project Title>

- **Feature Slug**: `<feature-slug>`
- **Owner**: `delivery-manager`
- **Status**: `In Review` <!-- In Review | Approved -->
- **Verdict**: `Go` <!-- Go | No-Go -->
- **Last Updated**: `YYYY-MM-DD`
- **Target Branch / Commit**: `<branch-name>` / `<pending>`

---

## 1. Phase Gate Audit

| Phase | Artifact | Owner | Status | Blocking Issues |
| :--- | :--- | :--- | :---: | :---: |
| Requirements | [01-requirements.md](./01-requirements.md) | `requirements-engineer` | `Approved` | 0 |
| Design | [02-design.md](./02-design.md) | `sw-designer` | `Approved` | 0 |
| Implementation | [03-implementation.md](./03-implementation.md) | `sw-implementer` | `In Review` / `Approved` | 0 |
| Code Review | [04-code-review.md](./04-code-review.md) | `sw-code-reviewer` | `Approved` | 0 |
| Verification | [05-test-report.md](./05-test-report.md) | `sw-tester` | `Approved` | 0 |

---

## 2. End-to-End Traceability Summary

| Req ID | Priority | Design Component | Test Case(s) | Verified |
| :--- | :--- | :--- | :--- | :---: |
| `FR-001` | `Must` | `<Component>` | `TC-001`, `TC-002` | `Yes` |
| `NFR-001` | `Must` | `<Mechanism>` | `TC-003` | `Yes` / `Manual` |

---

## 3. Release Notes / Changelog Entry

```markdown
### Added / Changed / Fixed
- **<Feature Title>**: <User-facing summary of what shipped.>
```

---

## 4. Rollout & Rollback Plan

### Rollout Steps
1. <Build/deploy or merge step>
2. <Config/migration/feature-flag step, or "None required">
3. <Post-deploy smoke check>

### Rollback Plan
1. <Safe revert command, e.g., `git revert <commit-sha>`, or feature-flag disable>
2. <Data/config rollback steps, or "Stateless — no data rollback required">

---

## 5. Residual Risks & Follow-Ups

- <Any non-blocking `Minor`/`Low` items, deferred `Should`/`Could` requirements, or staging-only NFR checks>

---

## 6. Git Delivery Plan

- **Branch**: `feat/<feature-slug>`
- **Commit Message**: `feat(<feature-slug>): <concise summary>`
- **Files to Stage**:
  - `<path/to/file>`
  - `docs/sdlc/<feature-slug>/`
- **Remote Actions Requested**: `None (local commit only)` <!-- or Push / Tag / PR -->

# Test Plan & Verification Report: <Feature / Project Title>

- **Feature Slug**: `<feature-slug>`
- **Owner**: `sw-tester`
- **Status**: `In Review` <!-- In Review | Approved -->
- **Verdict**: `Passed` <!-- Passed | Failed -->
- **Test Round**: `1`
- **Last Updated**: `YYYY-MM-DD`
- **Upstream Artifacts**: [01-requirements.md](./01-requirements.md) | [02-design.md](./02-design.md) | [04-code-review.md](./04-code-review.md)

---

## 1. Executive Summary

<2–4 sentences summarizing verification scope, pass/fail results, regression health, and release readiness from a QA perspective.>

| Suite | Command | Passed | Failed | Skipped | Coverage |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Feature / Acceptance Tests | `<command>` | 0 | 0 | 0 | — |
| Full Regression Suite | `<command>` | 0 | 0 | 0 | — |

---

## 2. Requirement Coverage Summary

| Requirement Type | Total In-Scope | Good (Positive) Covered | Bad (Negative / Edge) Covered | Coverage % |
| :--- | :---: | :---: | :---: | :---: |
| Functional (`FR-xxx`) | 0 | 0 | 0 | `100%` |
| Acceptance Criteria (`AC-xxx.y`) | 0 | 0 | 0 | `100%` |
| Testable NFRs (`NFR-xxx`) | 0 | 0 | 0 | `100%` |

---

## 3. Requirements-to-Test Traceability Matrix (Black-Box)

| Test ID | Traces To (`FR`/`AC`/`NFR`) | Case Polarity (`Good` / `Bad`) | Category | Public Entrypoint Tested | Test File / Location | Result |
| :--- | :--- | :---: | :--- | :--- | :--- | :---: |
| `TC-001` | `FR-001`, `AC-001.1` | `Good` | Happy Path | `<API / CLI / Public fn>` | `<path/to/test>` | `Pass` |
| `TC-002` | `FR-001`, `AC-001.2` | `Bad` | Invalid Input / Boundary | `<API / CLI / Public fn>` | `<path/to/test>` | `Pass` |
| `TC-003` | `NFR-001` | `Good` / `Bad` | NFR / Limit | `<API / CLI / Public fn>` | `<path/to/test>` | `Pass` / `Manual` |

---

## 4. Defects Found

<!-- If no defects found, write "None." -->

### BUG-001: <Short Title>
- **Severity**: `High` <!-- Critical | High | Medium | Low -->
- **Status**: `Open` <!-- Open | Resolved -->
- **Traces To**: `FR-001`, `AC-001.2`, `TC-002`
- **Reproduction**: `<Exact failing test command or step-by-step repro>`
- **Expected**: <Behavior required by `01-requirements.md` / `02-design.md`>
- **Actual**: <Observed failure / output>
- **Suspected Area**: `<file:line or module>`

---

## 5. Residual Risks & Non-Automated Verification

- <e.g., `NFR-002` peak load test requires staging environment — flag for Delivery Manager>

---

## 6. Next Action

- <If `Failed`: Route open `BUG-xxx` items to `sw-implementer` for fix and return for Round N+1.>
- <If `Passed`: Ready for release audit and delivery by `delivery-manager`.>

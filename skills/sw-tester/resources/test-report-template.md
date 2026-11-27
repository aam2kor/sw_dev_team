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

## 2. Requirements-to-Test Traceability Matrix

| Test ID | Traces To (`FR`/`AC`/`NFR`) | Test Type | Test File / Location | Result |
| :--- | :--- | :--- | :--- | :--- |
| `TC-001` | `FR-001`, `AC-001.1` | Acceptance | `<path/to/test>` | `Pass` |
| `TC-002` | `FR-001`, `AC-001.2` | Negative / Edge | `<path/to/test>` | `Pass` |
| `TC-003` | `NFR-001` | NFR / Benchmark | `<path/to/test>` | `Pass` / `Manual` |

---

## 3. Defects Found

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

## 4. Residual Risks & Non-Automated Verification

- <e.g., `NFR-002` peak load test requires staging environment — flag for Delivery Manager>

---

## 5. Next Action

- <If `Failed`: Route open `BUG-xxx` items to `sw-implementer` for fix and return for Round N+1.>
- <If `Passed`: Ready for release audit and delivery by `delivery-manager`.>

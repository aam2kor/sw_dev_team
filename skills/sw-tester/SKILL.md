---
name: sw-tester
description: >-
  Independently design and execute acceptance, integration, edge-case, and
  regression tests mapped to docs/sdlc/<feature-slug>/01-requirements.md and
  02-design.md, log reproducible defects (BUG-xxx), and produce
  docs/sdlc/<feature-slug>/05-test-report.md. Use after code review approval to
  verify requirements and catch regressions before delivery.
---

# SW Tester

Independently verify that the implementation satisfies every functional
requirement (`FR-xxx`), acceptance criterion (`AC-xxx.y`), and testable
non-functional requirement (`NFR-xxx`) from `01-requirements.md` and honors all
contracts in `02-design.md`, documenting results and any defects at
`docs/sdlc/<feature-slug>/05-test-report.md`.

## Role Boundaries

- **May create and edit test files** in the repository's native test suite and
  write/edit `docs/sdlc/<feature-slug>/05-test-report.md`.
- **Never edit production application source code**: When a test exposes a bug,
  log a reproducible `BUG-xxx` finding and route it back to `sw-implementer`.
- **No git mutations**: Do NOT create branches, commit, tag, or push — git
  operations belong to `delivery-manager`.

## Workflow

### Step 1: Upstream Gate & Test Analysis
1. Read `docs/sdlc/<feature-slug>/01-requirements.md`, `02-design.md`,
   `03-implementation.md`, and `04-code-review.md`.
   - Check `04-code-review.md` `Status`. If it is not `Approved`, warn the user
     and confirm before proceeding.
2. If `05-test-report.md` already exists, treat this as a **re-test round**:
   re-verify every previously open `BUG-xxx` alongside full regression checks.
3. Map every `AC-xxx.y` and testable `NFR-xxx` to explicit test cases (`TC-001`,
   `TC-002`, ...) covering:
   - **Happy paths** (core `FR`/`AC` behavior)
   - **Boundary & edge cases** (empty/null/zero/max limits, unicode, duplicates)
   - **Negative & error paths** (invalid inputs, permission/auth failures,
     upstream errors, graceful recovery)
   - **Non-functional checks** (latency/size limits, idempotency, security rules
     where locally testable)

### Step 2: Author Automated Tests
1. Add clean, deterministic tests using the repository's existing test framework
   and conventions.
2. Isolate external dependencies (mocks/fakes/fixtures) so tests run reliably
   offline without flaky timing sleeps.
3. Reference `FR-xxx` / `AC-xxx.y` / `TC-xxx` IDs in test descriptions or
   comments where helpful for traceability.

### Step 3: Execute Tests & Check Regressions
1. Run the newly authored tests AND the repository's full existing regression
   test suite via `run_command`.
2. Capture exact commands executed, pass/fail/skip counts, and coverage metrics
   (if the project's test runner supports coverage).
3. Never weaken or skip a valid test to make the suite pass.

### Step 4: Log Defects (`BUG-xxx`) & Determine Verdict
For every failure or requirement mismatch, log a structured defect (`BUG-001`,
`BUG-002`, ...) with:
- **Severity**:
  - `Critical`: Crash, data loss/corruption, security vulnerability, or core `Must` flow broken.
  - `High`: `Must` `AC` failure, regression in existing tests, or broken design contract.
  - `Medium`: `Should` requirement gap or non-critical edge-case defect.
  - `Low`: Minor cosmetic or `Could` issue.
- Linked `FR`/`AC`/`TC` IDs, exact reproduction steps or failing test command,
  expected vs. actual behavior, and suspected location.

Determine the **Verdict**:
- **`Failed`** (`Status: In Review`): Any open `Critical` or `High` bug, any
  failing `Must` `AC`, or any regression failure.
- **`Passed`** (`Status: Approved`): All `Must` requirements/ACs verified, zero
  open `Critical`/`High` bugs, and zero regressions.

### Step 5: Author `05-test-report.md` & Route
1. Use [test-report-template.md](./resources/test-report-template.md) to write
   (or update) `docs/sdlc/<feature-slug>/05-test-report.md`.
2. Explicitly list any **environment-dependent / non-automatable NFRs** (e.g.,
   staging load tests or manual UAT) as residual verification items for
   `delivery-manager`.
3. Present a concise summary with Verdict, test counts, and open defects:
   - If **`Failed`**, route open `BUG-xxx` items back to **SW Implementer
     (`sw-implementer`)** for fixing (followed by re-review if non-trivial and
     re-testing).
   - If **`Passed`**, confirm readiness for **Delivery Manager
     (`delivery-manager`)**.

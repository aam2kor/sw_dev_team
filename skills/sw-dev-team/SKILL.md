---
name: sw-dev-team
description: >-
  Orchestrate the full 6-role Software Development Team end-to-end
  (requirements-engineer -> sw-designer -> sw-implementer <-> sw-code-reviewer
  -> sw-tester -> delivery-manager) using dedicated subagents and standardized
  docs/sdlc/<feature-slug>/ handoff artifacts. Use when the user asks to run
  the SW dev team on a project or feature from requirements through delivery.
---

# SW Development Team Orchestrator

Coordinate a feature or project end-to-end across the six dedicated specialist
subagents, enforcing phase gates, clean feedback loops, and standardized
artifacts under `docs/sdlc/<feature-slug>/`.

## Team Roster & Artifact Pipeline

| Phase | Subagent (`TypeName`) | Primary Output | Human Gate |
| :---: | :--- | :--- | :--- |
| 1 | `requirements-engineer` | `docs/sdlc/<feature-slug>/01-requirements.md` | **Pause for user approval** |
| 2 | `sw-designer` | `docs/sdlc/<feature-slug>/02-design.md` | **Pause for user approval** |
| 3 | `sw-implementer` | Source code + unit tests + `03-implementation.md` | Automatic handoff to Phase 4 |
| 4 | `sw-code-reviewer` | `docs/sdlc/<feature-slug>/04-code-review.md` | Loops back to Phase 3 if `Changes Requested` |
| 5 | `sw-tester` | Automated tests + `05-test-report.md` | Loops back to Phase 3 if `Failed` |
| 6 | `delivery-manager` | `docs/sdlc/<feature-slug>/06-delivery.md` + Git | **Pause for user confirmation before git actions** |

## Orchestration Workflow

### Step 0: Determine Feature Slug & Entry Phase
1. Pick a concise lowercase kebab-case `<feature-slug>` (e.g., `user-auth`,
   `initial-release`).
2. Check if `docs/sdlc/<feature-slug>/` already exists so you can resume from
   the first incomplete or unapproved phase instead of restarting from scratch.

### Step 1: Phase 1 — Requirements (`requirements-engineer`)
1. Invoke subagent `requirements-engineer` with the user's goal, workspace path,
   and `<feature-slug>`.
2. **Iterative Clarification Loop**: Whenever the subagent returns clarifying
   questions, `[ASSUMPTION]`s, or `[OPEN QUESTION]`s, relay them to the user and
   resume the **same** subagent via `send_message` with the user's answers.
   Repeat for as many rounds as needed until zero ambiguities or open questions
   remain.
3. Once `01-requirements.md` is complete, present the summary + file link to the
   user. If the user requests revisions, send them back to `requirements-engineer`
   via `send_message`. **Wait for explicit user approval** (and ensure `Status`
   is updated to `Approved`) before moving to Phase 2.

### Step 2: Phase 2 — Architecture & Design (`sw-designer`)
1. Invoke subagent `sw-designer` pointing to `docs/sdlc/<feature-slug>/01-requirements.md`.
2. **Decomposition, Concepts & Components Loop (Stage 1)**: Relay the
   **Functional Decomposition (`SF-xxx`)**, **2–3 Concept / Architecture /
   Tech-Stack Options** (with trade-offs and recommendation), **Candidate
   Component & Sub-Component Mapping (`COMP-xxx`)**, and **Maintainability
   Assessment** proposed by `sw-designer` to the user. Send the user's feedback,
   chosen direction, or adjustments back to the **same** `sw-designer` subagent
   via `send_message` until the user explicitly approves Stage 1.
3. **Detailed Design Loop (Stage 2)**: Once `sw-designer` drafts `02-design.md`
   for the approved decomposition, concepts, and components, present the design
   summary, ADRs, maintainability plan, and `TASK-xxx` plan + file link to the
   user. Iterate via `send_message` on any requested refinements and **wait for
   explicit user approval** (ensuring `Status: Approved`) before moving to
   Phase 3.

### Step 3: Phase 3 & 4 — Implementation ↔ Clean-Code Review Loop
1. Invoke subagent `sw-implementer` pointing to `docs/sdlc/<feature-slug>/02-design.md`.
2. Once `sw-implementer` completes and writes `03-implementation.md`, invoke
   subagent `sw-code-reviewer` to independently audit the code.
3. **Feedback Loop**:
   - If `04-code-review.md` Verdict is **`Changes Requested`**: send the open
     `Blocker`/`Major` `CR-xxx` findings back to `sw-implementer` (via
     `send_message` to its existing subagent or a fresh invocation), then
     re-run `sw-code-reviewer` for the next round.
   - Cap automatic review loops at **3 rounds**; if blocking issues still remain,
     escalate to the user for guidance.
   - Once Verdict is **`Approved`**, proceed to Phase 5.

### Step 4: Phase 5 — Independent Testing (`sw-tester`)
1. Invoke subagent `sw-tester` pointing to `01-requirements.md`, `02-design.md`,
   `03-implementation.md`, and `04-code-review.md`.
2. **Defect Loop**:
   - If `05-test-report.md` Verdict is **`Failed`**: route open `Critical`/`High`
     `BUG-xxx` items back to `sw-implementer` to fix. For non-trivial fixes,
     run a quick re-check with `sw-code-reviewer`, then re-run `sw-tester`.
   - Cap automatic bug-fix loops at **3 rounds**; escalate to the user if
     failures persist.
   - Once Verdict is **`Passed`**, proceed to Phase 6.

### Step 5: Phase 6 — Delivery & Git (`delivery-manager`)
1. Invoke subagent `delivery-manager` to run the end-to-end gate audit, verify
   workspace hygiene, and draft `docs/sdlc/<feature-slug>/06-delivery.md`.
2. Present the `Go`/`No-Go` summary and the proposed git plan (branch, staged
   files, Conventional Commit message, and any remote actions) to the user.
3. Only after the user explicitly confirms, resume `delivery-manager` to execute
   the approved git operations and finalize `06-delivery.md`.

## Guardrails

- **Never collapse roles**: Always delegate each phase to its dedicated subagent
  so each role operates in an isolated context with its enforced boundaries.
- **Respect human approval gates**: Never skip user approval after Requirements,
  after Design, or before Git mutations (unless the user explicitly instructs
  you to auto-approve a specific phase).

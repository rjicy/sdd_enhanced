# TASKS: <Feature Name>

> **Gate 3 artifact.** Break `PLAN.md` into discrete, independently verifiable units.
> Stop after this is written and get human confirmation before IMPLEMENT.

---

## Task format

Each task must satisfy:
- Completable in one focused session
- Touches ≤ 5 files
- Has an explicit **Acceptance** (exact completion criteria, referencing SPEC §)
- Has a concrete **Verify** step (exact command or manual check)
- `[P]` if parallelizable with other `[P]` tasks in the same phase
- **Env-flag tasks**: `Verify` must run baseline (flag OFF) + treatment (flag ON) on the same slice — not treatment only

---

## Phase 0: <phase name — e.g., Data layer>

- [ ] **Task**: <short action verb + object>
  - **Acceptance**: <what "done" means, link to SPEC §>
  - **Verify**: `<exact shell command, test path, or manual step>`
  - **Files**: `<paths>`
  - `[P]`: no

- [ ] **Task**:
  - **Acceptance**:
  - **Verify**:
  - **Files**:
  - `[P]`:

---

## Phase 1: <phase name — e.g., Core logic>

- [ ] **Task**: [P]
  - **Acceptance**:
  - **Verify**:
  - **Files**:

- [ ] **Task**: [P]
  - **Acceptance**:
  - **Verify**:
  - **Files**:

---

## Phase 2: <phase name — e.g., Integration + benchmarks>

- [ ] **Task**:
  - **Acceptance**: SPEC §1 success criteria met on real dataset
  - **Verify**: `<exact benchmark command>`
  - **Files**:

---

## Self-audit checklist (run after IMPLEMENT of each task)

For every completed task, compare output against SPEC:

- ✅ Acceptance criteria met:
- ❌ Not covered (explain or propose SPEC amendment):
- ⚠️ Uncertain items (surface for human review):
- 🛑 **Flywheel check**: if any test or Verify failed, was the autonomous diagnose→fix→retest loop run to completion before continuing? (never advance on broken baseline; escalate to user only at hard boundary)

> When the **last** task here completes, Gate 4 Step 7 auto-generates `COMPLETION_RECORD.md`.

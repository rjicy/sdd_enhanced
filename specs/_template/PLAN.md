# PLAN: <Feature Name>

> **Gate 2 artifact.** Read-only analysis of `SPEC.md`. **No code written yet.**
> After this is written, Gate 2.5 (Plan Quality Judge) runs automatically — a hard gate with
> an autonomous Flywheel. On all-PASS you get one `[y / n / edit]` confirmation before TASKS.md.
>
> If you find the SPEC needs changes, go back to Gate 1 and update SPEC.md first — do not silently drift.

---

## Module breakdown

| Module | Responsibility | Interacts with |
|---|---|---|
|  |  |  |

---

## Data model

Core entities and their relationships. Diagram or prose.

---

## API / interface contracts

For each public surface (endpoint, function signature, CLI):

- **Name**:
- **Input**:
- **Output**:
- **Errors**:

---

## Implementation sequence

### Phase 0: Foundation (blocks everything else)
-

### Phase 1: Core logic
- [P]
- [P]

### Phase 2: Integration
-

`[P]` = parallelizable. Everything else is sequential.

---

## Constitutional gates (all must pass before Gate 2.5)

- [ ] **Simplicity**: module count is reasonable, no over-engineering
- [ ] **Anti-abstraction**: frameworks / libraries used directly, not wrapped
- [ ] **Integration-first**: tests use real services / datasets, not mocks
- [ ] **Test-first**: tests will be written before implementation

---

## Judge checklist (Gate 2.5 — filled by the judge pipeline, do not edit by hand)

Binary verdict per dimension (PASS / FAIL / UNKNOWN). Aggregated by DimensionAwareFilter into a **three-way** overall verdict: any FAIL → **FAIL (revisable)** → Flywheel; any evidence-insufficient UNKNOWN → **BLOCKED** (not fixable by editing PLAN — needs SPEC / return to Gate 1); all PASS → **PASS**.

| Dim | Name | Verdict | Evidence (one line) |
|---|---|---|---|
| D1 | Abstraction Level |  |  |
| D2 | SPEC Fidelity |  |  |
| D3 | Scope Containment |  |  |
| D4 | Assumption Explicitness |  |  |
| D5 | Actionability |  |  |
| D6 | Edge Case Coverage (conditional) | N/A |  |

**Overall:** ____ (PASS / FAIL / BLOCKED)  ·  **Auto-revisions (N):** ____

---

## Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
|  |  |  |  |

---

## Open questions from PLAN analysis

New `[NEEDS CLARIFICATION]` items surfaced during planning. If any, go back to Gate 1 to resolve before proceeding.

- [ ] [NEEDS CLARIFICATION]

---

## Judge log (appended by Gate 2.5 — newest last)

Each Flywheel iteration appends an entry headed `### Iteration N — <timestamp>` (verdicts before
the revision + the exact changes the reviser applied). **Only `judge-revise` writes the
`### Iteration ` heading** — the Gate 2.5 HALT cap counts `^### Iteration ` lines to derive the
iteration number. The final PASS/FAIL/BLOCKED report from the aggregator is appended on
completion and must **not** use that heading (or it would inflate the count).

<!-- judge-revise / judge-aggregate append below this line -->

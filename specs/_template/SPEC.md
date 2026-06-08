# SPEC: <Feature Name>

> **Gate 1 artifact.** Stop after this is written and get human confirmation before writing PLAN.md.

---

## Assumptions (surface before spec'ing)

List what you're assuming so the human reviewer can catch wrong assumptions early.
Gate 1 Step 1.5 (Assumption Mining) actively probes these six categories — record findings here,
and push anything unresolved into Open Questions.

- **User / stakeholder** (who uses this? how?):
- **Technical environment** (OS, runtime, infra, auth):
- **Data** (format, volume, availability, freshness):
- **Dependency** (other services / teams / APIs):
- **Performance** (load, latency, concurrency):
- **Security** (trust model, permissions):
- **Rollback / failure** (what happens when it breaks?):
- Out of scope (what we're NOT building):
- Reusing (existing systems, auth, APIs, datasets):

---

## 1. Objective

- **What** (one sentence):
- **Why** (user/business/research value):
- **MPP — Maximum Possible Product** (one concrete, ambitious sentence: "If this feature is fully successful, the ideal outcome is: ___"):
- **Success Criteria** (measurable — not "good UX", but e.g., "P95 latency < 200ms", "F1 ≥ 0.75 on HotpotQA dev"):
  - [ ]
  - [ ]

---

## 2. Tech Stack

- Language / runtime:
- Libraries + versions (exact):
- External services / APIs:
- Testing framework:

---

## 3. Commands

- Install / setup:
- Build:
- Test:
- Lint / format:
- Run (dev / bench):

---

## 4. Project Structure

List files this feature will create or modify:

```
<project>/
  <new or modified paths>
```

Public interface (what other modules will see):

---

## 5. Testing Strategy

- Framework:
- Location (unit / integration / benchmark):
- Coverage target:
- **No-mock rule**: integration tests must hit real services / real datasets, not mocks
- Acceptance thresholds (link back to §1 success criteria):

---

## 6. Boundaries

### ✅ Always (no approval needed)
-

### ⚠️ Ask First (needs confirmation)
-

### 🚫 Never
-

---

## Open Questions

Everything uncertain gets a `[NEEDS CLARIFICATION]` entry here. Never silently assume.

- [ ] [NEEDS CLARIFICATION]
- [ ] [NEEDS CLARIFICATION]

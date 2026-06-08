# JUDGE EXAMPLES — few-shot calibration for Gate 2.5

> Boundary examples for the **binary** dimension judges (PASS / FAIL / UNKNOWN). These are not
> numeric-scale calibration — judging is binary — but worked examples that show *where the line
> is*, so judges stay consistent. A judge agent may be given the relevant example(s) as
> few-shot context. Keep examples short and quote-driven.

---

## D1 — Abstraction Level

**FAIL (too granular)** — PLAN says:
> "In `search()`, loop `for doc in candidates:` and call `score = bm25(doc.tokens, q.tokens)`,
> then `heapq.nlargest(k, scored)`."
Why FAIL: line-level logic / specific function calls. A PLAN is a contract, not code.
Suggestion: collapse to "Module `reranker`: re-scores candidate docs with BM25, returns top-k."

**FAIL (too abstract)** — PLAN says:
> "Module `engine`: handles everything about search."
Why FAIL: one-liner, vague responsibility, no interface. A dev cannot decompose it.

**PASS** — PLAN says:
> "Module `reranker` — Responsibility: re-rank candidate docs by BM25 relevance.
> Interface: `rerank(query: str, candidates: list[Doc], k: int) -> list[Doc]`. No I/O."
Why PASS: module + responsibility + interface, no implementation detail.

---

## D2 — SPEC Fidelity

**FAIL** — SPEC §1 criterion "P95 latency < 200ms" has no PLAN module mentioning latency,
caching, or performance. `covered_by: NOT COVERED`. → overall D2 FAIL.

**PASS** — every SPEC §1 criterion maps to ≥1 module; e.g. "F1 ≥ 0.75" → module `evaluator`
("computes F1 on the dev set"). All `covered_by` non-empty, confidence high.

**UNKNOWN** — criterion reads "must feel responsive" (un-traceable, no threshold). Return
UNKNOWN for that criterion rather than guessing — and note that BP1 should have caught it.

---

## D3 — Scope Containment

**FAIL** — SPEC §6 Never: "no new external services." PLAN module `cache` says "use Redis."
Breach: introduces an external dependency the SPEC forbids. Suggestion: use the in-process
cache already in `<code>/util/`, or move Redis to Open Questions for explicit approval.

**PASS** — every module's dependencies appear in SPEC §2 Tech Stack or §6 Always; nothing new.

---

## D4 — Assumption Explicitness

**FAIL** — PLAN states "the upstream API returns sorted results" but SPEC never says so.
New hidden assumption (category: dependency). risk_if_wrong: re-ranking breaks silently.
Suggestion: add `[NEEDS CLARIFICATION: is the upstream API guaranteed sorted?]`.

**PASS** — no unresolved `[NEEDS CLARIFICATION]` remain and the PLAN introduces no new implicit
assumption beyond what SPEC already states.

---

## D5 — Actionability

**FAIL** — module `sync`: "keeps things consistent." No interface, no defined behavior — Gate 3
cannot write a task for it without guessing. Suggestion: state inputs/outputs and the
consistency guarantee (e.g. "last-write-wins on key collision").

**PASS** — every module has a concrete interface and a responsibility a dev could turn into a
verifiable task immediately.

---

## D6 — Edge Case Coverage (conditional, high-risk feature types)

**auth — FAIL** — PLAN covers login/logout but never mentions token expiry or concurrent login.
`missing_items: [token expiry, concurrent login]` (both high-risk). Suggestion: add a session
module handling expiry + a rule for concurrent sessions.

**crud-api — PASS** — PLAN explicitly handles partial update, soft delete, pagination empty/last
page, and concurrent-write conflict. Remaining checklist items IMPLICITLY_COVERED → not a FAIL.

**data-pipeline — UNKNOWN** — PLAN is too sparse to tell whether malformed records are handled.
Return UNKNOWN (hands it to the human) rather than guessing MISSING and triggering churn.

---

## Aggregator note

DimensionAwareFilter: a PASS anywhere never excuses a FAIL elsewhere. Any FAIL → overall FAIL.
Any UNKNOWN → overall FAIL (blocked) — never silently PASS. D6 = "N/A" does not participate.

---
name: sdd
description: Spec-Driven Development — gate-by-gate feature planning (SPEC → PLAN → JUDGE → TASKS → IMPLEMENT) with an automated Plan Quality Judge layer
trigger: /sdd
---

# /sdd — Spec-Driven Development skill (execution flow)

> **This is an execution script.** When `/sdd` is invoked, follow the steps below. Do not ask the user to follow them manually.

## When to use

**Use** when: new feature requiring >30 min of work, multi-file changes, architectural decisions, ambiguous or incomplete requirements

**Skip** when: single-line fixes, typos, clearly scoped one-file changes, ablation/spike experiments

---

## Invocation patterns

| Input | Action |
|---|---|
| `/sdd gate1: <goal>` | Start new feature at Gate 1 (SPECIFY) |
| `/sdd gate2` | Advance active feature to Gate 2 (PLAN) → runs Gate 2.5 JUDGE automatically |
| `/sdd gate3` | Advance active feature to Gate 3 (TASKS) |
| `/sdd gate4 task <N>` | Execute Task N (Gate 4 IMPLEMENT) |
| `/sdd judge` | Run Gate 2.5 Plan Quality Judge on the active feature's `PLAN.md` (standalone) |
| `/sdd judge m<N>_<slug>` | Run the judge on a specific feature's `PLAN.md` |
| `/sdd judge --dims d2,d6` | Run only the named dimensions (quick re-check) |
| `y` / `yes` / `proceed` | Auto-advance to next gate |
| `n` / `stop` | Halt flow |
| `edit` | Pause for user edit; resume on `done` |

### Active feature resolution

1. **Explicit**: user says `feature: m<N>_<slug>` in the invocation
2. **Implicit**: most recently modified directory under `<specs>/m*_*/` (exclude `_template`)
3. **Multiple recent edits**: ask user to disambiguate

---

## Step 0: Path resolution (MANDATORY — run before any gate logic)

**Every `/sdd` invocation begins here.** Do not read any other gate's steps, do not launch any subagent, do not touch any file until Step 0 completes. Writing to an unresolved path creates dirty state that is expensive to untangle later.

### Step 0.1 — read project CLAUDE.md

Open the active project's `CLAUDE.md` (git root). Look for a section named `## Project paths`.

### Step 0.2 — resolve placeholders

| Placeholder | Meaning | If `## Project paths` declares it | Default |
|---|---|---|---|
| `<specs>` | SDD artifact directory | use declared value | `./specs` |
| `<experience>` | milestone docs directory | use declared value | `./experience` |
| `<code>` | source code directory | use declared value | `./src` |
| `<tests>` | test directory | use declared value | `./tests` |

Defaults resolve relative to the project root (directory containing `CLAUDE.md`, typically the git root).

### Step 0.3 — validate

For every resolved path: confirm the directory exists on disk. If any required directory is missing (e.g., `<specs>` does not exist yet), STOP and report to user. Do not auto-create in a guessed location.

### Step 0.4 — cache for this invocation

Hold the resolved paths in working memory for all subsequent steps of this invocation. On a cross-session resume (new Claude Code session), Step 0 runs again from the fresh CLAUDE.md.

---

## Gate 1: SPECIFY

Triggered by `/sdd gate1: <goal>`.

### Step 1 — launch research team (parallel Agent calls)

Launch both in a single parallel tool block:

- **Explore** subagent (`subagent_type: Explore`, thoroughness: `medium`)
  - Task: find artifacts relevant to the goal under `<experience>/`, `<code>/`, `<specs>/`, `<tests>/`
  - Report: file paths + one-sentence relevance per finding

- **general-purpose** subagent (opportunistic — skip if goal is purely internal refactor with no external analog)
  - Task: WebSearch for 1–2 high-star GitHub solutions or authoritative references
  - Report: URLs + key ideas (summarize only, do not download)

Merge results into an **evidence bundle**.

### Step 1.5 — Assumption Mining (NEW · BP2 · Opus)

Before deriving the SPEC, actively excavate assumptions that the goal + evidence are making
but not stating. This is **active probing**, distinct from D4's later passive counting.

Launch one **Opus** subagent (general-purpose, model: opus) with the evidence bundle and goal.
Ask it to surface implicit assumptions across these categories and recommend where each lands:
user/stakeholder · technical-environment (OS/runtime/infra/auth) · data (format/volume/freshness)
· dependency (services/APIs) · performance (load/latency/concurrency) · security (trust/permissions)
· rollback/failure. For each: `{assumption, category, risk_if_wrong, action}` where action ∈
`add to SPEC §2 Tech Stack | add to SPEC §6 Boundaries | add to Open Questions`.

Feed the surfaced assumptions into Step 3 so they become explicit SPEC content or
`[NEEDS CLARIFICATION]` items — never silently absorbed.

### Step 2 — derive feature identity

- `feature_slug`: snake_case, derived from the goal's core noun/verb (e.g., `bm25_reranker`, `alias_expansion`)
- `milestone_prefix`: `m<N>` where N = current milestone, auto-inferred from latest-mtime `<experience>/M<N>_*.md`. If ambiguous, ask the user.
- `feature_dir`: `<specs>/<milestone_prefix>_<feature_slug>/`

### Step 3 — derive SPEC.md fields (core rule: derive or flag, never fabricate)

For every field across SPEC.md's seven sections (Assumptions, Objective, Tech Stack, Commands, Project Structure, Testing, Boundaries):

- **Evidence supports a value** → fill in, append inline citation: `(derived from <experience>/M<N>_plan.md §3)` or `(from <code>/retrieval.py::search_fn)`
- **Evidence does not support** → mark `[NEEDS CLARIFICATION: <what evidence is missing>]`

Fold the Step 1.5 assumptions into the **Assumptions** block (use the six categories as sub-tags) and into Open Questions where unresolved.

**Do not invent defaults.** Unsupported fields must be flagged, not guessed. This is the load-bearing rule of the skill.

### Step 3.5 — MPP & Measurability Check (NEW · BP1 · Opus)

After SPEC fields are drafted, before presenting, run one **Opus** evaluative subagent
(general-purpose, model: opus) over SPEC §1:

1. **MPP** — write one concrete, ambitious sentence: "If this feature is fully successful, the
   ideal outcome is: ___" (the Maximum Possible Product). Insert it into SPEC §1 Objective.
2. **Measurability** — classify each Success Criterion: `MEASURABLE` (has a threshold/number/
   binary check) · `VAGUE` (subjective: fast/good/easy, no number) · `BINARY` (clear yes/no,
   acceptable). For each `VAGUE` item, propose a measurable reformulation.

If `vague_count > 0`, revise SPEC §1 (or flag) before presenting. SPEC §1 already requires
measurable criteria — this step **enforces** that rule automatically.

### Step 4 — write artifacts

1. Run: `cp -r <specs>/_template <feature_dir>`, then `rm -f <feature_dir>/JUDGE_EXAMPLES.md` — `JUDGE_EXAMPLES.md` is a **shared** calibration reference and stays in `<specs>/_template/`; judges read it from there, it is not per-feature. (`COMPLETION_RECORD.md` is left as a stub and is filled by Gate 4 Step 7.)
2. Fill `<feature_dir>/SPEC.md` with derived content + citations + MPP statement
3. Leave `PLAN.md` and `TASKS.md` in template form (untouched)

### Step 5 — present for review

Reply with:
1. Derived identity: `<feature_dir>` path
2. Inline excerpt of Objective (incl. MPP), Success Criteria, Boundaries
3. Evidence-citation count per section
4. List of `[NEEDS CLARIFICATION]` items (if any)
5. Prompt: **"SPEC written at `<feature_dir>/SPEC.md`. Proceed to Gate 2 (PLAN)? [y / n / edit]"**

---

## Gate 2: PLAN

Triggered by `/sdd gate2` or `y` after Gate 1.

### Step 1 — precondition check

- Read `<feature_dir>/SPEC.md`
- If any `[NEEDS CLARIFICATION]` items remain unresolved, STOP and report to user. Do not proceed.

### Step 2 — analysis via Plan subagent

Launch `subagent_type: Plan` (model: sonnet — second-strongest; its output is reviewed downstream by the Opus judges) with SPEC.md as input. Prompt it to produce:
- Module breakdown (responsibilities + interactions)
- Data model (entities + relationships)
- API / interface contracts (exact signatures or endpoints)
- Implementation sequence (dependency-ordered phases)
- Parallel `[P]` vs sequential classification
- Risks + mitigations

**No code. Plan subagent only reads the repo, does not modify.**

### Step 3 — write PLAN.md

Fill `<feature_dir>/PLAN.md` from the subagent's output. Preserve evidence citations where derivation is non-obvious.

### Step 4 — constitutional gate self-check

Before the judge, verify PLAN satisfies all four:
- **Simplicity**: module count reasonable
- **Anti-abstraction**: libraries used directly, not wrapped
- **Integration-first**: tests hit real services / datasets
- **Test-first**: tests defined before implementation

If any fails, revise PLAN.md before continuing.

### Step 4.5 — Plan Quality Judge (NEW · Gate 2.5)

Run the **Plan Quality Judge Pipeline** (see the dedicated section below). It is a HARD GATE:
- Judges auto-revise the PLAN on FAIL (Flywheel) until all dimensions PASS.
- There is **no override**.
- On all-PASS, present a single endpoint confirmation before advancing.
- Only a hard boundary (3rd flywheel iteration / SPEC §6 boundary / architectural dead-end) HALTs and escalates.

### Step 5 — present for review (endpoint confirmation)

Reached only when Gate 2.5 returned all-PASS. Reply with:
1. Module breakdown summary (one line per module)
2. Implementation sequence (phase list)
3. Top 3 risks
4. Constitutional gate check results
5. **Gate 2.5 judge summary**: per-dimension PASS table + number of auto-revisions (N) + link to PLAN.md `## Judge log`
6. Prompt: **"Gate 2.5 PASS after N auto-revisions. PLAN at `<feature_dir>/PLAN.md`. Proceed to Gate 3 (TASKS)? [y / n / edit]"**

On `edit` → user modifies PLAN.md → `done` → re-enter Step 4.5 (re-judge).

---

## Gate 2.5 — Plan Quality Judge Pipeline

> Invoked by Gate 2 Step 4.5, or standalone via `/sdd judge`. Hard gate, no override, autonomous Flywheel, single endpoint confirmation. All judging uses the strongest model (Opus); preprocessing uses second-strongest (Sonnet). Each dimension runs as its **own isolated subagent** — judges never see each other's verdicts. Prompts live in `.claude/agents/judge-*.md`, not inlined here.

**Step 1 — extract (preprocessing).** Launch `judge-extract` (model: sonnet). Input: PLAN.md + SPEC §1 + SPEC §6. Output: neutral facts summary + `feature_type` + task-specific rubric. Wait for it. This summary (facts only, no verdicts) is the shared input for every judge.

**Step 2 — parallel dimension judges (single message, isolated).** In ONE tool block, launch the core five as separate isolated subagents, each `model: opus`, each receiving only the neutral extract:
- `judge-d1` (Abstraction Level)
- `judge-d2` (SPEC Fidelity)
- `judge-d3` (Scope Containment)
- `judge-d4` (Assumption Explicitness)
- `judge-d5` (Actionability)

Do **not** batch multiple dimensions into one subagent — that shares context and pollutes independence.

**Step 3 — conditional D6.** If `feature_type ∈ {auth, crud-api, data-pipeline, async-job, search}`, launch `judge-d6` (model: opus, isolated). Else record `d6_result = "N/A"`. (May run in parallel with Step 2.)

**Step 4 — aggregate.** Launch `judge-aggregate` (model: opus) with all dimension verdicts. It applies DimensionAwareFilter → overall PASS/FAIL + prioritized action list. Any FAIL → overall FAIL. Any UNKNOWN → overall FAIL (blocked); never treat UNKNOWN as PASS.

**Step 5 — route (HARD GATE — no override; single endpoint confirm).**
- If **all PASS** → append the judge report to PLAN.md `## Judge log`; return to the caller's endpoint confirmation (Gate 2 Step 5, or print summary for `/sdd judge`). **Do not auto-advance without the single `[y / n / edit]` confirmation.**
- If **FAIL / any UNKNOWN** → **FLYWHEEL** (no user input mid-loop):
  1. Launch `judge-revise` (model: opus — the only agent that writes PLAN.md). It applies the action list and appends a `## Judge log` iteration entry.
  2. `iteration += 1`; re-run from Step 1.
  3. Loop until all PASS.
- **Hard boundary → HALT + escalate** full judge + revision history to the user (no override, cannot force-advance):
  - 3rd flywheel iteration still FAIL, OR
  - a revision would touch SPEC §6 (boundary) — `judge-revise` never self-authorizes, OR
  - architectural dead-end / no progress between iterations.

> Loop counting and branching are prose-driven and best-effort (a SKILL.md is instructions, not code) — keep the orchestration flat and simple. The 3-iteration cap mirrors the Gate 4 Flywheel.

### `/sdd judge` standalone

Resolve the active feature (or the one named), read its `PLAN.md` + `SPEC.md`, and run the
pipeline above. With `--dims d2,d6`, run only those dimension judges + aggregate (skip the
flywheel; just print the report). Typical use: after a manual PLAN edit, re-verify without
re-running all of Gate 2.

---

## Gate 3: TASKS

Triggered by `/sdd gate3` or `y` after Gate 2.5 endpoint confirmation.

### Step 1 — read SPEC + PLAN

### Step 2 — decompose into tasks

Each task must satisfy:
- Completable in one focused session
- Touches ≤ 5 files
- `Acceptance:` references a specific SPEC § criterion
- `Verify:` is an exact shell command or manual step
- `[P]` marker if independent of other `[P]` tasks in the same phase
- **Env-flag rule**: if the task's behavior depends on an env flag, `Verify:` must include two commands — one with the flag OFF (baseline) and one with the flag ON (treatment) on the same data slice. Treatment-only runs cannot prove the flag works.

### Step 3 — write TASKS.md

Order by dependency. Group by phase (Phase 0: foundation, Phase 1: core, Phase 2: integration, etc.).

### Step 4 — present for review

Reply with:
1. Task count per phase
2. First 3 task headers as preview
3. Parallelism summary (total `[P]` tasks)
4. Prompt: **"TASKS written at `<feature_dir>/TASKS.md`. Start IMPLEMENT with `/sdd gate4 task 1`"**

---

## Gate 4: IMPLEMENT

Triggered by `/sdd gate4 task <N>`. **One task per invocation.**

### Step 1 — read SPEC + TASKS, locate Task N

### Step 2 — write tests first (TDD)

- Create test files per Task's `Files:` list
- Run tests; they must fail initially (otherwise task is trivial or test is wrong)

### Step 3 — implement

- Edit/create source files to make tests pass
- Re-run tests after each significant change
- **Flywheel rule**: if tests fail at any point, STOP all downstream work immediately. Spawn an agent team to diagnose → fix → re-test autonomously (loop until pass). Escalate to user only at hard boundaries: 3 failed iterations, architectural dead-end, cost ceiling breach, destructive action needed, or SPEC §6 boundary violation.

### Step 4 — run Verify

Execute the exact `Verify:` command from TASKS.md. Must pass.
- **Flywheel rule**: if Verify fails, re-enter the autonomous diagnose→fix→re-test loop (Step 3 Flywheel rule). Do not advance to the next task until Verify is green.

### Step 5 — self-audit

Compare output against SPEC acceptance criteria:
- ✅ Criteria met (list each)
- ❌ Not covered (explain; propose SPEC amendment if needed)
- ⚠️ Uncertain (surface for human review)

### Step 6 — present for review

Reply with:
1. Files modified (list)
2. Test results (pass/fail counts)
3. Verify command output (summary)
4. Self-audit table
5. Prompt: **"Task N complete. Next: `/sdd gate4 task <N+1>`, or specify another."**

### Step 7 — Feature Completion Record (NEW · BP4 · Opus)

When the **last** task in TASKS.md completes, auto-generate `<feature_dir>/COMPLETION_RECORD.md`
from `_template/COMPLETION_RECORD.md`. Launch one **Opus** subagent (model: opus) to fill it:
- Original Intent + MPP (copied verbatim from SPEC §1 at Gate 1 time)
- What Was Built (files created/modified, test results, Verify outcomes)
- **Intent Alignment Verdict** — per Success Criterion: ✅ ALIGNED / ⚠️ PARTIAL / ❌ DRIFT, with evidence
- Assumptions that proved true/false (from Step 1.5 mining)
- Edge cases handled (from D6)
- Reuse notes for future similar features

Then copy it into `<experience>/` so it becomes Gate 1 research evidence for the next similar
feature (knowledge flywheel). This is the rollout-time intent-alignment check — it catches
"code passes tests but doesn't solve the business problem."

---

## Rules (apply to all gates)

- **Gates are sequential.** If user invokes `/sdd gate3` without gate2 artifacts existing, refuse and explain.
- **Gate 2.5 is a hard gate.** No override. The Flywheel auto-revises until PASS or a hard boundary; only then does it stop. PASS still requires the single endpoint `[y / n / edit]` confirmation before Gate 3.
- **Judging uses the strongest model.** All dimension judges, the aggregator, the reviser, and the BP1/BP2/BP4 checks run on Opus. SPEC derivation, PLAN analysis, and judge preprocessing run on Sonnet. Each dimension judge is an isolated subagent — never batch multiple dimensions into one.
- **Binary verdicts.** Judges output PASS / FAIL / UNKNOWN + rationale + evidence quotes — no numeric scores. UNKNOWN never counts as PASS.
- **SPEC is SSOT.** If implementation diverges from SPEC in Gate 4, either stop and update SPEC first, or halt and ask the user. `judge-revise` never self-authorizes a SPEC §6 change.
- **Derive, never fabricate.** Every non-trivial value must carry an evidence citation or `[NEEDS CLARIFICATION]` marker.
- **`edit` flow.** On `edit` reply: stop; user modifies the file; user replies `done` → re-read the file and re-present for review (Gate 2.5 re-judges).
- **Cross-session resume.** New session + `/sdd gate2` (or later) → agent locates active feature via most recently modified `<specs>/m*_*/` directory (excluding `_template`).
- **Step 0 is not optional.** Every invocation, every gate — resolve paths first. See Step 0 above.

---

## Sources (reference only — do not fetch)

Derived from: GitHub Spec Kit (seven-command workflow + constitution system), Addy Osmani agent-skills (six-section spec template + boundary tiers), and the DeepLearning.AI SDD course (task decomposition + self-audit patterns). The Plan Quality Judge layer (Gate 2.5) is informed by the CodeRabbit agent-orchestration blog (plan-as-quality-gate, LLM-judge library, abstraction-level tradeoff), Anthropic's "Demystifying evals for AI agents" (per-dimension isolated judges, binary verdicts, calibration), and AdaRubric (task-adaptive rubric + DimensionAwareFilter). URLs intentionally omitted so agents do not trigger network fetches.

Operational rules merged from project feedback:
- **Flywheel — autonomous diagnose/fix/retest loop on miss**: halt downstream on miss, run agent-team diagnose→fix→retest autonomously until pass; escalate to user only at hard boundaries (3-iteration cap / architectural dead-end / quota / destructive / SPEC boundary)
- **Verify env flags with A/B on same slice**: treatment-only runs cannot prove a flag works; always run baseline OFF + treatment ON on a matched data slice

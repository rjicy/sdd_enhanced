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
| `/sdd --init` | Create the declared `## Project paths` directories (first-run bootstrap), then re-run Step 0 |
| `y` / `yes` / `proceed` | Auto-advance to next gate |
| `n` / `stop` | Halt flow |
| `edit` | Pause for user edit; resume on `done` |

### Active feature resolution

1. **Explicit**: user says `feature: m<N>_<slug>` in the invocation
2. **Implicit**: most recently modified directory matching `<specs>/m*_*/` case-insensitively (exclude `_template`). mtime is acceptable *here* because "active feature" is inherently the one most recently worked on — but if two dirs were touched in the same operation, fall to step 3 rather than guess.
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

### Step 0.3 — validate (with `--init` escape hatch)

For every resolved path: confirm the directory exists on disk.

If any required directory is missing (e.g., `<specs>` does not exist yet):

- **Default**: STOP and report to the user *which* paths are missing. Do not silently auto-create in a guessed location.
- **Offer an explicit bootstrap**: present the option `/sdd --init` (or accept it if the user already passed it). `/sdd --init` creates exactly the declared `## Project paths` directories at the project root (`mkdir -p`, each holding a `.gitkeep`), **seeds `<experience>/CURRENT_MILESTONE` with `1` if that file is absent** (so the first feature lands under `m1_` without a prompt), then re-runs Step 0 from the top. This is the *only* sanctioned auto-create path — it creates the **declared** layout, never a guessed one, and it requires the user to opt in.

The distinction: STOP-by-default preserves "never write to an unresolved path"; `--init` gives a first-run project a one-command way out instead of a dead end.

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
- `milestone_prefix`: always lowercase `m<N>` (this is the canonical form used everywhere — feature dirs, experience files, glob patterns). N = current milestone, resolved in this order:
  1. **Explicit marker (preferred — not mtime)**: read `<experience>/CURRENT_MILESTONE` if it exists; its content is the integer N. This file is the single source of truth for the active milestone and removes all mtime fragility. **Writers**: `/sdd --init` seeds it with `1`; if absent, Gate 1 Step 4 writes the glob-resolved N once (so later runs are deterministic). To roll over to a new milestone, a human edits this one-line file — it is **never auto-bumped**, which is exactly what keeps milestone identity stable across `git checkout`/`cp`.
  2. **Fallback glob**: if no marker, match `<experience>/m<N>_*.md` **case-insensitively** (accepts legacy `M<N>_…`) and take the highest N (numeric, not mtime — a `git checkout`/`cp`/editor-touch must not change the answer).
  3. **Ambiguous / none**: ask the user; do not guess.
- `feature_dir`: `<specs>/<milestone_prefix>_<feature_slug>/` (always lowercase `m`)

> **Naming canon**: the milestone token is lowercase `m<N>` in every path — `<specs>/m<N>_<slug>/`, `<experience>/m<N>_*.md`, and all globs. Uppercase `M<N>` is legacy; globs match it case-insensitively for back-compat, but new artifacts are always written lowercase.

### Step 3 — derive SPEC.md fields (core rule: derive or flag, never fabricate)

For every field across SPEC.md's seven sections (Assumptions, Objective, Tech Stack, Commands, Project Structure, Testing, Boundaries):

- **Evidence supports a value** → fill in, append inline citation: `(derived from <experience>/m<N>_plan.md §3)` or `(from <code>/retrieval.py::search_fn)`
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
4. If `<experience>/CURRENT_MILESTONE` is absent, write the resolved milestone N to it (one line). This establishes the deterministic marker for future runs; never overwrite/auto-bump an existing one (milestone roll-over is a human edit — see Step 2).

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

**Step 4 — aggregate.** Launch `judge-aggregate` (model: opus) with all dimension verdicts. It applies DimensionAwareFilter → overall verdict + prioritized action list. Never treat UNKNOWN as PASS. The aggregator emits **one of three** overall verdicts (not two):

- **PASS** — every dimension PASS.
- **FAIL (revisable)** — ≥1 dimension FAIL on a *plan-quality* ground (abstraction, fidelity, scope, actionability, …) that editing `PLAN.md` can plausibly fix. → goes to the Flywheel.
- **BLOCKED (evidence-insufficient)** — ≥1 dimension returned UNKNOWN *because the SPEC/PLAN lacks the information needed to decide* (missing context, undefined criterion). This is **not** revisable by rewriting the PLAN — `judge-revise` cannot synthesize evidence it doesn't have. → does **not** enter the Flywheel; see Step 5.

The aggregator must tag each UNKNOWN as either "evidence-insufficient" (→ BLOCKED) or, if the judge could decide but the plan is wrong, fold it into FAIL. If unsure, default to BLOCKED — looping a reviser over missing evidence just burns iterations to the HALT cap.

**Step 5 — route (HARD GATE — no override; single endpoint confirm).**

> **Iteration counting (explicit, file-derived — not in-memory).** Before each route decision, set `iteration` = (number of lines matching the exact token `^### Iteration ` in PLAN.md `## Judge log`) + 1. Only `judge-revise` ever emits a `### Iteration ` heading — the aggregator's PASS/FAIL/BLOCKED report must **not** contain that token — so this count equals the number of revisions already applied. **Always re-derive it from the file**, never from a remembered counter — prose orchestration across subagent round-trips cannot be trusted to hold a running integer. The 3-iteration HALT cap is checked against this file-derived count, so it survives cross-session resume and re-entry.

- If **PASS** (all dims) → append the judge report to PLAN.md `## Judge log`; return to the caller's endpoint confirmation (Gate 2 Step 5, or print summary for `/sdd judge`). **Do not auto-advance without the single `[y / n / edit]` confirmation.**
- If **FAIL (revisable)** → **FLYWHEEL** (no user input mid-loop):
  1. Re-derive `iteration` from the file (above). If `iteration > 3` → HALT (cap reached).
  2. Launch `judge-revise` (model: opus — the only agent that writes PLAN.md). It applies the action list and appends a `### Iteration <iteration>` entry to `## Judge log` (this entry is what increments the file-derived count).
  3. Re-run from Step 1.
  4. Loop until PASS or a hard boundary.
- If **BLOCKED (evidence-insufficient UNKNOWN)** → **do NOT flywheel.** HALT immediately and escalate to the user with the specific missing evidence each UNKNOWN judge named. The fix lives in the SPEC, not the PLAN: the user (or a return to Gate 1) supplies the missing context, then re-run the judge. Routing this into the reviser would loop pointlessly to the cap.
- **Hard boundary → HALT + escalate** full judge + revision history to the user (no override, cannot force-advance):
  - file-derived `iteration` exceeds 3 (i.e., 3 revisions already logged and still not PASS), OR
  - a revision would touch SPEC §6 (boundary) — `judge-revise` never self-authorizes, OR
  - architectural dead-end / no progress between iterations (the new `### Iteration` entry's `Applied:` list is empty or repeats the prior one).

> Branching is prose-driven (a SKILL.md is instructions, not code) — keep the orchestration flat and simple. But the iteration **count** is no longer best-effort: it is the number of logged `### Iteration` entries in PLAN.md, so re-entry and cross-session resume read the same value. The 3-iteration cap mirrors the Gate 4 Flywheel.

### `/sdd judge` standalone

Resolve the active feature (or the one named), read its `PLAN.md` + `SPEC.md`, and run the
pipeline above. With `--dims d2,d6`, run only those dimension judges + aggregate (skip the
flywheel; just print the report). Typical use: after a manual PLAN edit, re-verify without
re-running all of Gate 2.

**Partial-run verdict semantics (do not over-claim).** When `--dims` runs only a *subset* of
dimensions, the aggregator must **not** emit an `overall PASS`/`overall FAIL` — a true overall
verdict requires every dimension. Instead print a **partial** result, e.g.
`partial: d2 PASS, d6 PASS (4 dims not run — overall verdict not established)`. An `overall PASS`
is reserved for a full pipeline run; a partial run can surface a FAIL (a single failing named
dimension is still a real failure) but can never certify overall PASS. This keeps `--dims` honest
as a *quick re-check*, not a gate bypass.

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
- **Cross-session resume.** New session + `/sdd gate2` (or later) → agent locates the active feature via the most recently modified `<specs>/m*_*/` directory (case-insensitive; excluding `_template`); if several share a near-identical mtime (e.g. just after a `git checkout`/`cp` touched many dirs), ask the user rather than guess. Milestone N is resolved separately — from `CURRENT_MILESTONE` / numeric-max glob, never mtime (see Gate 1 Step 2).
- **Step 0 is not optional.** Every invocation, every gate — resolve paths first. See Step 0 above.

---

## Self-modification safety (when the artifact under SDD *is* this skill)

These rules apply only when an SDD run targets the SDD machinery itself — `SKILL.md`, any
`.claude/agents/judge-*.md`, or this project's `CLAUDE.md`. They close the meta-circular hazards
that the ordinary feature rules above do not anticipate.

- **SKILL.md is the constitution — it outranks any feature SPEC.** The rules in this file (and the
  judge prompts) govern *how* every feature is built, including a feature that proposes to edit
  them. No feature SPEC, PLAN, or aggregator action list may relax, delete, or override a rule in
  this `## Rules` block (or `## Self-modification safety`) as a side effect of getting a plan to
  PASS. Changing the constitution is a deliberate, human-authored act — never a Flywheel byproduct.
- **`judge-revise` may never touch the machinery.** The reviser writes `PLAN.md` only (it already
  cannot touch SPEC/TASKS/source). It additionally must **never** edit `SKILL.md`, any
  `judge-*.md`, or `CLAUDE.md` — even when the feature *is* about improving them. If an action list
  would require such an edit, the reviser HALTs with `halt_reason: "skill-machinery edit — needs human"`.
- **Snapshot the skill at run start; never live-edit the file you are executing.** Skill prose is
  re-read at gate boundaries and on cross-session resume. A run that modifies `SKILL.md`/judge
  prompts must do so on a **copy or branch**, validate it out-of-band, and swap it in only between
  runs — never rewrite the instructions an in-flight run is still interpreting (non-atomic, leads
  to a run following two different rulebooks).
- **Editing a judge prompt is judged by the *unmodified* judges.** If the feature changes
  `judge-dX.md`, the Gate 2.5 pass that evaluates that change must run the **pre-edit** judge
  prompts (a judge must not grade a change to itself). Apply the judge-prompt edit only after the
  plan to make it has PASSed under the old judges, then re-validate via the next run's snapshot.
- **No eval substrate yet → prose changes get human review, not an auto-PASS.** Until an eval
  harness exists (see roadmap), a change to the skill machinery cannot be certified by a deterministic
  Verify. Gate 4 for such a change degrades to: re-judge + explicit human sign-off. Do not pretend a
  `grep`/lint check proves the *logic* is correct.

---

## Sources (reference only — do not fetch)

Derived from: GitHub Spec Kit (seven-command workflow + constitution system), Addy Osmani agent-skills (six-section spec template + boundary tiers), and the DeepLearning.AI SDD course (task decomposition + self-audit patterns). The Plan Quality Judge layer (Gate 2.5) is informed by the CodeRabbit agent-orchestration blog (plan-as-quality-gate, LLM-judge library, abstraction-level tradeoff), Anthropic's "Demystifying evals for AI agents" (per-dimension isolated judges, binary verdicts, calibration), and AdaRubric (task-adaptive rubric + DimensionAwareFilter). URLs intentionally omitted so agents do not trigger network fetches.

Operational rules merged from project feedback:
- **Flywheel — autonomous diagnose/fix/retest loop on miss**: halt downstream on miss, run agent-team diagnose→fix→retest autonomously until pass; escalate to user only at hard boundaries (3-iteration cap / architectural dead-end / quota / destructive / SPEC boundary)
- **Verify env flags with A/B on same slice**: treatment-only runs cannot prove a flag works; always run baseline OFF + treatment ON on a matched data slice

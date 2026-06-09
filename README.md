# sdd_enhanced

**Spec-Driven Development for Claude Code, with an automated Plan Quality Judge.**

A Claude Code skill that runs feature work through sequential, human-confirmed gates —
**SPEC → PLAN → JUDGE → TASKS → IMPLEMENT** — and inserts a hard-gated, self-correcting
**Plan Quality Judge** (Gate 2.5) between planning and task breakdown. The plan is the highest-
leverage artifact in agentic coding; this skill makes its quality *measurable and enforced*
instead of eyeballed.

> Design rationale & architecture: [`sdd_enhanced_design.html`](sdd_enhanced_design.html) (open in a browser).

---

## Why

A plan that is too detailed goes stale the moment the codebase shifts; a plan that is too vague
lets the agent fill in assumptions — which is the original problem. Finding the working level of
abstraction needs a *quantifiable* check, not human vibes. `sdd_enhanced` adds a library of
isolated LLM judges that score specific dimensions of plan quality and auto-revise the plan until
it passes — inspired by CodeRabbit's agent-orchestration work, Anthropic's evals guidance, and
the AdaRubric DimensionAwareFilter.

## The gate flow

```
/sdd gate1: <goal>
      │
  ┌───▼────┐   ┌────────┐   ┌─────────────┐   ┌────────┐   ┌──────────────┐
  │ Gate 1 │ → │ Gate 2 │ → │  Gate 2.5   │ → │ Gate 3 │ → │   Gate 4     │
  │ SPECIFY│   │  PLAN  │   │   JUDGE ✦   │   │ TASKS  │   │  IMPLEMENT   │
  └───┬────┘   └────────┘   └──────┬──────┘   └────────┘   └──────┬───────┘
  SPEC.md      PLAN.md      hard gate +        TASKS.md     code + tests +
  +MPP +       (no code)    autonomous         (Acceptance  COMPLETION_RECORD
  assumptions               Flywheel           + Verify)    (BP4, → experience/)
  (BP1/BP2)                                                 TDD + test Flywheel
```

Each gate stops for a human `[y / n / edit]`. **Gate 2.5 runs automatically** and is the heart
of the skill.

## Gate 2.5 — the Plan Quality Judge

```
PLAN written
   │  judge-extract (Sonnet) ── neutral facts + feature_type + task rubric
   ▼
   ├─ judge-d1 ┐                          (5 isolated Opus judges, in parallel)
   ├─ judge-d2 │  each sees ONLY the neutral extract — never each other's verdict
   ├─ judge-d3 │  binary verdict: PASS / FAIL / UNKNOWN + evidence quotes
   ├─ judge-d4 │
   ├─ judge-d5 ┘   + judge-d6 (conditional, high-risk feature types)
   ▼
   judge-aggregate (Opus) ── DimensionAwareFilter: any FAIL/UNKNOWN → overall FAIL
   ▼
 ┌─ FAIL → judge-revise (Opus) auto-edits PLAN.md → re-judge  ◄─┐  (Flywheel, no user input)
 │         loops until PASS, or HALTs at a hard boundary ───────┘
 │         (3rd iteration / would touch SPEC §6 / dead-end)
 └─ all PASS → ONE endpoint confirmation [y / n / edit] → Gate 3
```

### The six dimensions

| Dim | Name | Checks | Pass |
|---|---|---|---|
| D1 | Abstraction Level | not too granular (line-level) / not too vague | right altitude |
| D2 | SPEC Fidelity | every SPEC §1 criterion mapped to a module | 100% covered |
| D3 | Scope Containment | nothing outside SPEC §6 boundaries | no breach |
| D4 | Assumption Explicitness | no unresolved `[NEEDS CLARIFICATION]`, no new hidden assumptions | clean |
| D5 | Actionability | each module decomposable into tasks without guessing | yes |
| D6 | Edge Case Coverage *(conditional)* | type-specific forgotten workflows (auth / crud-api / data-pipeline / async-job / search) | no high-risk gap |

## Design principles

- **Model tiering** — all *judging* (D1–D6 + aggregator + reviser + the Gate-1/4 BP checks) runs
  on the strongest model (**Opus**); *generation/preprocessing* (SPEC, PLAN, extract) runs on
  the second-strongest (**Sonnet**). Set per-agent in each agent file's `model:` frontmatter.
- **Dimension isolation** — one subagent per dimension, each in its own context. A strong
  dimension can't mask a weak one; verdicts converge only at the aggregator.
- **Binary verdicts** — `PASS / FAIL / UNKNOWN` + rationale + evidence quotes (no 1–5 scales).
  `UNKNOWN` never counts as PASS. Aligned with Anthropic's evals guidance.
- **Hard gate + autonomous Flywheel + single endpoint confirmation** — no override; the only
  manual stop in Gate 2.5 is the final confirmation on all-PASS.
- **Best practices baked in** — BP1 MPP & measurability (Gate 1), BP2 assumption mining (Gate 1),
  BP4 completion record + knowledge flywheel into `experience/` (Gate 4).

## Repository layout

```
sdd_enhanced/
├── CLAUDE.md                       # SDD rules + Project paths (paste into a project's CLAUDE.md)
├── README.md                       # this file
├── sdd_enhanced_design.html        # full design doc (rationale, trade-offs, decisions)
├── .claude/
│   ├── skills/sdd/SKILL.md         # the execution script (project-discoverable skill)
│   │   └── README.md               # skill usage
│   └── agents/                     # 9 judge subagents (auto-discovered)
│       ├── judge-extract.md        # Sonnet · preprocessing
│       ├── judge-d1.md … judge-d6.md   # Opus · isolated binary dimension judges
│       ├── judge-aggregate.md      # Opus · DimensionAwareFilter
│       └── judge-revise.md         # Opus · Flywheel reviser (only agent that writes PLAN.md)
└── specs/_template/                # SPEC / PLAN / TASKS / COMPLETION_RECORD / JUDGE_EXAMPLES
```

Per-project runtime dirs — `experience/`, `src/`, `tests/`, and feature dirs `specs/m<N>_<slug>/`
— are **not** part of the skill; they live in the target project and are created/validated at run
time (Step 0 checks they exist; Gate 1 creates the feature dir).

---

## Install (into a project)

Run these from anywhere; set `SDD` to this package and `PROJ` to your target project.

```bash
SDD=/path/to/sdd_enhanced     # this skill package (clone of this repo)
PROJ=/path/to/your-project    # the project to install into

# 1. skill — project-local (simplest); or install once at ~/.claude/skills/sdd to share
mkdir -p "$PROJ/.claude/skills/sdd" && cp "$SDD/.claude/skills/sdd/"*.md "$PROJ/.claude/skills/sdd/"

# 2. judge subagents — per project (or ~/.claude/agents for all projects)
mkdir -p "$PROJ/.claude/agents" && cp "$SDD/.claude/agents/"judge-*.md "$PROJ/.claude/agents/"

# 3. templates
mkdir -p "$PROJ/specs" && cp -r "$SDD/specs/_template" "$PROJ/specs/_template"

# 4. RUNTIME DIRECTORIES — required: Step 0.3 STOPs if any is missing.
#    These names must match the Project paths table in step 5 (default: specs/experience/src/tests).
#    (Alternative: skip this and run `/sdd --init` once inside the project — it creates the
#     declared dirs AND seeds experience/CURRENT_MILESTONE=1 for you.)
mkdir -p "$PROJ/specs" "$PROJ/experience" "$PROJ/src" "$PROJ/tests"

# 5. CLAUDE.md — add the SDD section + Project paths to the PROJECT ROOT CLAUDE.md
#    (create it if absent; if it exists, paste the SDD block at the top)
#    Then EDIT the "## Project paths" table to match your real layout (e.g. <code> -> ./app),
#    and make sure those dirs exist (step 4).
cat "$SDD/CLAUDE.md"   # copy its SDD section into "$PROJ/CLAUDE.md"
```

**Heads-up for a brand-new project:** `experience/` is empty, so Gate 1 can't infer the
milestone `m<N>` and will ask. Easiest fix: run `/sdd --init`, which seeds
`experience/CURRENT_MILESTONE` with `1` so features land under `specs/m1_*` without a prompt.
(You can also just create that one-line file yourself, or drop a stub `experience/m1_overview.md`.)

**Model access:** the judge agents pin `model: opus` (judging) and `model: sonnet`
(preprocessing) in their frontmatter — your Claude Code must be able to use those models, else
they fall back and the "strongest-model judging" guarantee weakens.

### Verify the install

Reopen/reload Claude Code in `$PROJ` (so the skill + agents are discovered), then:

```
/sdd gate1: <one-sentence goal>
```

If it enters Gate 1 (research → SPEC → stops at `[y / n / edit]`), you're set. If it reports
"directory missing, STOP", run `/sdd --init` (or revisit step 4) and confirm the Project paths
table matches those dirs.

## Usage

```
/sdd gate1: <one-sentence goal>   # SPEC (+ MPP, assumption mining) → stops [y/n/edit]
y                                  # → PLAN → Gate 2.5 judge (auto, hard gate) → endpoint confirm
/sdd judge                         # run Gate 2.5 standalone on the active PLAN.md
/sdd judge --dims d2,d6            # re-check only named dimensions
/sdd gate4 task <N>               # implement task N (TDD + Flywheel); last task → COMPLETION_RECORD
```

---

## Honest limitations

- **Prose-driven control flow.** A `SKILL.md` is instructions, not code, so the Flywheel's
  *branching* is best-effort. The *iteration count*, however, is file-derived — it counts
  `### Iteration ` entries in PLAN.md's Judge log — so the 3-iteration HALT cap is enforceable and
  survives cross-session resume. The hard cap + the endpoint human confirmation are the safety nets.
- **LLM judges are probabilistic.** Per-dimension binary verdicts + required evidence quotes +
  the endpoint confirmation guard against an occasional false verdict, but can't eliminate it.
  `judge-revise` reads the SPEC and never self-authorizes a SPEC §6 change, which protects against
  a bad verdict driving a harmful edit.
- Built and validated end-to-end (a full SPEC→IMPLEMENT run found and fixed three real bugs);
  see the design doc for details.

## Credits / inspiration

[CodeRabbit — agent orchestration with Claude](https://claude.com/blog/how-coderabbit-used-claude-to-build-an-agent-orchestration-system)
· [Anthropic — Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
· AdaRubric (task-adaptive rubrics + DimensionAwareFilter)
· GitHub Spec Kit, Addy Osmani agent-skills, DeepLearning.AI SDD course.

## License

MIT — see [LICENSE](LICENSE).

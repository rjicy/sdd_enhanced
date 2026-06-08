# SDD — Spec-Driven Development Skill (with Plan Quality Judge)

Gate-by-gate feature planning: SPEC → PLAN → **JUDGE** → TASKS → IMPLEMENT.

This is the enhanced version: a **Gate 2.5 Plan Quality Judge** layer sits between PLAN and
TASKS. It uses isolated Opus judges (binary verdicts), an autonomous Flywheel that auto-revises
the plan until it passes, a hard gate (no override), and a single endpoint confirmation.

---

## Quick start

```
/sdd gate1: <one-sentence goal>   # start a new feature
y                                  # proceed to next gate
n                                  # halt
edit                               # pause for manual edit; resume with `done`
/sdd judge                         # run Gate 2.5 judge standalone on active PLAN.md
/sdd judge --dims d2,d6            # re-check only named dimensions
/sdd gate4 task <N>               # execute a specific task
```

---

## The gates

| Gate | Artifact | What happens | Model |
|---|---|---|---|
| 1. SPECIFY | `SPEC.md` | Research codebase + web; derive objective + MPP + measurable criteria + boundaries. Includes BP2 Assumption Mining (Step 1.5) and BP1 MPP/Measurability check (Step 3.5). | Sonnet derive · Opus checks |
| 2. PLAN | `PLAN.md` | Module breakdown, data model, interface contracts, sequencing. | Sonnet |
| 2.5 JUDGE | `PLAN.md` judge log | Hard gate. Sonnet extract → 5 isolated Opus dimension judges (D1–D5) + conditional D6 → Opus aggregate (DimensionAwareFilter). FAIL → Opus reviser auto-edits PLAN → re-judge (Flywheel) until PASS. | Opus |
| 3. TASKS | `TASKS.md` | Decomposed units, each with Acceptance + Verify command. | — |
| 4. IMPLEMENT | code + tests + `COMPLETION_RECORD.md` | TDD, self-audit, Flywheel on test failure. BP4 Completion Record at the end (Step 7). | Opus record |

Gate 2.5 runs the Flywheel without bothering you; on all-PASS it **stops once** for a
`[y / n / edit]` confirmation. Gates 1/3/4 stop and wait for human confirmation as usual.

---

## Model tiering

- **Tier S (Opus — strongest)**: every quality judgment — D1–D6 dimension judges, the aggregator, the Flywheel reviser, and the BP1/BP2/BP4 evaluative checks.
- **Tier A (Sonnet — second-strongest)**: SPEC derivation, PLAN analysis, and judge preprocessing (extract + rubric).

Each dimension judge runs as its **own isolated subagent** — judges never share context or see
each other's verdicts, so a strong dimension can't mask a weak one. Verdicts converge only at
the aggregator.

---

## What gets installed where

```
~/.claude/skills/sdd/
  SKILL.md          ← execution logic (this repo)
  README.md         ← this file

<your-project>/
  CLAUDE.md         ← add the SDD section (see repo-root CLAUDE.md)
  .claude/agents/   ← copy judge-*.md here (9 subagent definitions)
    judge-extract.md       (Sonnet · preprocessing)
    judge-d1.md … judge-d6.md   (Opus · isolated dimension judges)
    judge-aggregate.md     (Opus · DimensionAwareFilter)
    judge-revise.md        (Opus · Flywheel reviser — only agent that writes PLAN.md)
  specs/
    _template/
      SPEC.md  PLAN.md  TASKS.md  COMPLETION_RECORD.md  JUDGE_EXAMPLES.md
    m1_<feature>/   ← created by /sdd gate1
```

---

## Installing in a new project

### 1. Copy the skill file (one-time per machine)

```bash
mkdir -p ~/.claude/skills/sdd
cp skills/sdd/SKILL.md  ~/.claude/skills/sdd/SKILL.md
cp skills/sdd/README.md ~/.claude/skills/sdd/README.md
```

### 2. Copy the judge subagents into the project

```bash
mkdir -p <your-project>/.claude/agents
cp .claude/agents/judge-*.md <your-project>/.claude/agents/
```

(Or install them user-wide in `~/.claude/agents/` to reuse across projects.)

### 3. Copy the `_template` directory

```bash
mkdir -p <your-project>/specs
cp -r _template/ <your-project>/specs/_template/
```

The skill copies this template when creating a new feature. It now includes
`COMPLETION_RECORD.md` and `JUDGE_EXAMPLES.md`.

### 4. Add the SDD section to your project's `CLAUDE.md`

Paste the contents of this repo's root `CLAUDE.md` at the **top** of your project's `CLAUDE.md`,
and customize the **Project paths** table if your layout differs from the defaults.

---

## Design reference

The Gate 2.5 design (model tiering, binary verdicts, dimension isolation, autonomous Flywheel +
endpoint confirmation, the hard-gate decision) is documented in `sdd_enhanced_design.html`
(v1.4). It draws on the CodeRabbit agent-orchestration blog, Anthropic's "Demystifying evals for
AI agents," and AdaRubric (DimensionAwareFilter).

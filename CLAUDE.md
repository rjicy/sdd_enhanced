When the user types `/sdd`, invoke the Skill tool with `skill: "sdd"` before doing anything else.

---

# Development Workflow: Spec-Driven Development (SDD)

## When to apply SDD

Automatically suggest `/sdd gate1: <goal>` when the user describes:
- A new feature or module requiring >30 min of work
- Multi-file changes or architectural decisions
- Ambiguous or incomplete requirements

Skip for: single-line fixes, typos, clearly scoped one-file changes, ablation/spike experiments.

---

## The gates

Each gate produces one artifact and requires human confirmation before advancing.

| Gate | Artifact | Purpose |
|---|---|---|
| 1. SPECIFY | `SPEC.md` | Objective (incl. MPP), measurable success criteria, boundaries |
| 2. PLAN | `PLAN.md` | Module breakdown, data model, sequencing (no code) |
| 2.5 JUDGE | `PLAN.md` judge log | **Hard gate** — Opus binary judges score plan quality; autonomous Flywheel revises until PASS |
| 3. TASKS | `TASKS.md` | Decomposed verifiable units |
| 4. IMPLEMENT | code + tests + `COMPLETION_RECORD.md` | One task per session, self-audit against SPEC, completion record at the end |

Execution is automated via the `/sdd` skill. See `.claude/skills/sdd/SKILL.md` for the flow.

Artifacts live under `<specs>/m<N>_<slug>/`. Milestone-level plans stay in `<experience>/`. Both are path placeholders — see the **Project paths** section (if present) or default to `./specs` and `./experience`.

---

## Core rules

- **Gates are sequential.** Never skip.
- **Gate 2.5 is a hard gate (no override).** After PLAN is written, the Plan Quality Judge runs automatically: each dimension is an isolated Opus judge emitting a binary PASS/FAIL/UNKNOWN, aggregated into a **three-way** verdict — **PASS**, **FAIL (revisable)**, or **BLOCKED (evidence-insufficient UNKNOWN)**. On FAIL, an autonomous Flywheel (Opus reviser) edits PLAN.md and re-judges until all PASS or a hard boundary (3rd iteration, counted from PLAN.md's Judge log / SPEC §6 / dead-end) HALTs. On BLOCKED it does **not** flywheel — it HALTs and escalates, because missing evidence is fixed in the SPEC (or a return to Gate 1), not by rewriting the PLAN. On all-PASS, you get **one** `[y / n / edit]` endpoint confirmation before Gate 3.
- **Judging uses the strongest model.** All dimension judges, the aggregator, the reviser, and the Gate-1/Gate-4 evaluative checks (BP1 measurability, BP2 assumption mining, BP4 completion record) run on Opus. SPEC derivation, PLAN analysis, and judge preprocessing run on Sonnet.
- **SPEC is single source of truth.** If code diverges mid-implementation, update SPEC first. The reviser never self-authorizes a SPEC §6 boundary change.
- **Derive from evidence, do not fabricate.** When SPEC fields are uncertain, the agent must cite research evidence or mark `[NEEDS CLARIFICATION: <missing evidence>]` — never invent defaults.
- **BP4 Completion Record is mandatory** after the last Gate 4 task: auto-generate `COMPLETION_RECORD.md` and copy it into `<experience>/`.

---

## Invocation cheatsheet

```
/sdd gate1: <one-sentence goal>       # kick off new feature
y                                      # proceed to next gate
n                                      # halt
edit                                   # pause; resume with `done`
/sdd judge                             # run Gate 2.5 judge standalone on active PLAN.md
/sdd judge --dims d2,d6                # re-check only named dimensions
/sdd --init                            # first-run: create declared Project-paths dirs + seed milestone marker
/sdd gate4 task <N>                    # execute specific task
```

---

## Project paths

This demo project uses the default layout (all four directories exist at the project root):

| Placeholder | Resolves to |
|---|---|
| `<specs>` | `./specs` |
| `<experience>` | `./experience` |
| `<code>` | `./src` |
| `<tests>` | `./tests` |

The skill reads this section on every invocation (Step 0) and validates that each directory exists before touching anything.

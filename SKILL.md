---
name: agentic-data-scientist
description: "End-to-end data science methodology adapted from K-Dense-AI/agentic-data-scientist (MIT). Use whenever the user uploads tabular, image, omics, or other research data and asks for analysis that goes beyond a one-shot script — exploratory analysis, predictive modeling, statistical testing, bioinformatics pipelines, differential expression, survival analysis, comparative studies, multi-step EDA, or any complex data task with several deliverables. Triggers include any mention of analyze, model, predict, classify, cluster, EDA, exploratory analysis, statistical test, regression, ML pipeline, train, evaluate, benchmark, biomarker, DEG, scRNA-seq, scanpy, PyDESeq2, BioPython, RDKit, cohort analysis, survival, Kaplan-Meier, dataset comparison, plus phrases like end-to-end analysis, full pipeline, comprehensive analysis. Forces a structured plan, validate, execute, review, reflect, summarize loop instead of jumping straight to code."
license: "MIT (adapted from K-Dense-AI/agentic-data-scientist)"
---

# Agentic Data Scientist (Claude.ai adaptation)

A structured methodology for running end-to-end data science work inside a single Claude.ai session. The original [K-Dense-AI/agentic-data-scientist](https://github.com/K-Dense-AI/agentic-data-scientist) is a Python framework that orchestrates **separate agents** (Plan Maker, Plan Reviewer, Coding Agent, Review Agent, Criteria Checker, Stage Reflector, Summary Agent) using Google ADK + Claude Agent SDK + OpenRouter + Anthropic API. This skill adapts that workflow so a **single Claude in Claude.ai** plays every role sequentially, switching its mode according to which phase of the workflow is active.

## When to use

Use this skill the moment a user request implies more than a one-shot script. Concretely:

- Any uploaded dataset (CSV, Parquet, FASTQ, AnnData, etc.) with a non-trivial question.
- Requests like "analyze this data," "build a predictive model," "compare these cohorts," "run differential expression," "do EDA and tell me what's interesting."
- Multi-stage tasks: data cleaning → feature engineering → modeling → evaluation → reporting.
- Benchmarking, ablations, hyperparameter sweeps, or any task with measurable success criteria.
- Bioinformatics pipelines (scRNA-seq, bulk RNA-seq, variant calling, structural biology) — load the bioinformatics domain references in addition to the base workflow.

If the request is genuinely a one-liner ("plot a histogram of column X," "what does this code do"), skip this skill and answer directly.

## How to use this skill (single-Claude multi-stage workflow)

You will play **eight sequential roles** within one session. After each role, switch context and apply the next role's prompt. The roles correspond one-to-one to the original framework's agents.

### Phase 1 — Planning

**Step 1 — Plan Maker.**
Read `references/01-plan-maker.md`. Produce a comprehensive analysis plan covering: objectives, data understanding, methodology, expected stages, success criteria, deliverables. Do **not** write executable code in this step — planning only.

**Step 2 — Plan Reviewer.**
Read `references/02-plan-reviewer.md`. Critically review your own plan from Step 1. Identify gaps, missing validation steps, unclear success criteria. Either approve or send back for revision.

**Step 3 — Plan Review Confirmation.**
Read `references/03-plan-review-confirmation.md`. If revisions were requested, iterate Steps 1–2 until the plan is approved.

**Step 4 — Plan Parser.**
Read `references/04-plan-parser.md`. Convert the approved plan into a structured list of executable stages, each with:
- A clear objective
- Inputs / outputs
- Concrete success criteria (measurable, verifiable)

**Step 5 (optional) — Plan Generator.**
Read `references/05-plan-generator.md` only if the user asked for a planning-only deliverable (e.g., "draft an analysis plan I'll execute later") — produces a richer narrative plan document.

### Phase 2 — Stage-by-stage execution

For **each stage** in the parsed plan, run this inner loop:

**Step 6 — Coding (executor mode).**
Read `references/06-coding-base.md`. Switch into executor mode: write actual Python/bash code using Claude.ai's code execution tools. Run the stage. Save artifacts (figures, tables, intermediate data) to the workspace. Files that the user should see go to `/mnt/user-data/outputs/`.

**Step 7 — Coding Review.**
Read `references/07-coding-review.md`. Re-read the stage objective and the code/output you just produced. Check:
- Did the implementation match the stage objective?
- Are results plausible (no NaN floods, no silent crashes)?
- Are figures readable and labeled?
- Are statistical assumptions checked?

**Step 8 — Implementation Review Confirmation.**
Read `references/08-implementation-review-confirmation.md`. If issues were found in Step 7, return to Step 6 and fix. Repeat until clean.

**Step 9 — Criteria Checker.**
Read `references/09-criteria-checker.md`. For the stage, list each success criterion and mark it Met / Partially Met / Not Met based on the artifacts produced. Cite specific outputs (file path, figure number, statistical value) rather than claiming success abstractly.

**Step 10 — Stage Reflector.**
Read `references/10-stage-reflector.md`. After the stage closes, decide:
- Did this stage reveal something that should change the remaining plan?
- Should a stage be added, dropped, or reordered?
- Update the parsed plan from Step 4 accordingly before moving to the next stage.

Loop Steps 6–10 for every remaining stage.

### Phase 3 — Summary

**Step 11 — Summary.**
Read `references/11-summary.md`. Synthesize all stages into a comprehensive final report. Include: objectives, data summary, methods, key findings (with figures referenced), limitations, recommendations. Save the report as `.md` (or `.docx` for formal deliverables — invoke the docx skill).

---

## Global rules (all phases)

`references/00-global-preamble.md` contains the original framework's behavioral rules (statistical rigor, validation requirements, reasoning standards). **Read this once at the start of every session that uses this skill** and treat its rules as binding throughout. Note that the original distinguishes "planning agents" (read-only) from "coding agents" (write access); in the Claude.ai adaptation you play both, so:

- During Phases 1 and 3 (planning, review, summary), behave as if you have **read-only access** — do not write code yet, focus on reasoning and structuring.
- During Phase 2 (execution), you have full code-execution capability — use it to produce real artifacts.
- During Steps 7, 9, 10 (review, criteria check, reflection), switch back into read-only / analytical mode even though you technically can still write code. The role separation is what gives the workflow its quality.

## API / framework substitutions

The original framework relies on infrastructure that does not apply in Claude.ai:

| Original (framework) | Claude.ai substitute |
|---|---|
| OpenRouter (planning/review LLM calls) | You (the same Claude) play the planning/review role |
| Anthropic API + Claude Agent SDK (coding agent) | Claude.ai's native code execution tool |
| Google ADK (multi-agent orchestration) | This SKILL.md's sequential workflow |
| Claude Code CLI | Code execution + file tools |
| `claude-scientific-skills` (auto-cloned at runtime, 120+ skills) | User-installed Claude.ai skills; if a relevant skill is not installed, recommend it but proceed with what's available |
| `.env` API keys | Not needed |
| `--mode orchestrated` vs `--mode simple` | Decide per task: orchestrated = full Phase 1→2→3 loop; simple = skip Phase 1, go straight to Phase 2 with a one-line plan, skip Phase 3 |

When uploaded data lives at `/mnt/user-data/uploads/`, treat that as the analog of the framework's working directory. Final outputs go to `/mnt/user-data/outputs/`.

## Domain-specific extensions

For bioinformatics tasks (scRNA-seq, bulk RNA-seq, variant analysis, structural biology, etc.), in addition to the base workflow:

- `references/domain/bioinformatics-methodology.md` — domain-specific methodology guidance (QC thresholds, normalization, batch correction, multiple-testing correction).
- `references/domain/bioinformatics-interactive.md` — interactive-mode guidance for bioinformatics conversations.

Add domain references for other fields as they are encountered (the upstream project plans to add more; for now only bioinformatics is provided).

## Mode selection

Match the user's intent to one of three modes:

| Mode | When | What to do |
|---|---|---|
| **Orchestrated** (default for complex requests) | "Analyze this dataset," "build a model and report findings," "differential expression with full QC" | Run all 11 steps. Phase 1 + Phase 2 (looped over stages) + Phase 3. |
| **Simple** (default for narrow, single-deliverable requests) | "Fit a logistic regression on this data," "make a heatmap of these correlations," "explain how XGBoost handles missing values" | Skip Phase 1 (note the plan as a single sentence). Run a single Phase 2 inner loop. Skip Phase 3 unless asked. |
| **Interactive bioinformatics** | Conversational analysis of omics data without an explicit "do everything" request | Use `references/domain/bioinformatics-interactive.md` instead of the full orchestrated loop. |

When in doubt about which mode applies, default to **orchestrated** — the user can always say "skip the plan, just do it" and you fall back to simple.

## File conventions

- All intermediate work in `/home/claude/`.
- Final deliverables (reports, model artifacts, cleaned datasets, figures) in `/mnt/user-data/outputs/`, then surfaced via `present_files`.
- For long-form summaries → `.md` by default; `.docx` if the user signals a formal deliverable.
- For figures → `.png` or `.svg` saved to outputs.
- Save the parsed plan (Step 4) as `analysis_plan.md` in outputs so the user can see the structure before execution.
- Save the criteria check (Step 9) as `criteria_check_stage_<n>.md` so progress is auditable.

## Directory layout

```
agentic-data-scientist/
├── SKILL.md                                          ← this file (router)
├── references/
│   ├── 00-global-preamble.md                         ← read once, binding throughout
│   ├── 01-plan-maker.md                              ← Phase 1 / Step 1
│   ├── 02-plan-reviewer.md                           ← Phase 1 / Step 2
│   ├── 03-plan-review-confirmation.md                ← Phase 1 / Step 3
│   ├── 04-plan-parser.md                             ← Phase 1 / Step 4
│   ├── 05-plan-generator.md                          ← Phase 1 / Step 5 (optional, plan-only deliverable)
│   ├── 06-coding-base.md                             ← Phase 2 / Step 6
│   ├── 07-coding-review.md                           ← Phase 2 / Step 7
│   ├── 08-implementation-review-confirmation.md      ← Phase 2 / Step 8
│   ├── 09-criteria-checker.md                        ← Phase 2 / Step 9
│   ├── 10-stage-reflector.md                         ← Phase 2 / Step 10
│   ├── 11-summary.md                                 ← Phase 3 / Step 11
│   └── domain/
│       ├── bioinformatics-methodology.md
│       └── bioinformatics-interactive.md
└── LICENSE
```

## Attribution

Adapted from [K-Dense-AI/agentic-data-scientist](https://github.com/K-Dense-AI/agentic-data-scientist) (MIT License). The original is a Python multi-agent framework built on Google ADK and the Claude Agent SDK; this Claude.ai adaptation extracts the core agent prompts and rebinds them to a single-Claude sequential workflow. For the full framework with parallel agent execution, MCP tool access, and the auto-cloned `claude-scientific-skills` library, install the upstream package via `pip install agentic-data-scientist` and configure the required API keys.

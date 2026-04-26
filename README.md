# agentic-data-scientist (Claude.ai skill)

A structured methodology for running end-to-end data science work inside a single Claude.ai session, packaged as an installable skill. Adapted from [K-Dense-AI/agentic-data-scientist](https://github.com/K-Dense-AI/agentic-data-scientist) (MIT). The original is a Python multi-agent framework built on Google ADK and the Claude Agent SDK; this version extracts the core agent prompts and rebinds them to a **single-Claude sequential workflow** that runs natively in Claude.ai with no API keys, no Python install, and no external infrastructure.

## What's in the box

| Section | Contents |
|---|---|
| `SKILL.md` | Master router. Maps user intent to one of three modes (orchestrated / simple / interactive) and walks Claude through the 11-step workflow. |
| `references/00-global-preamble.md` | Behavioral rules read once per session — statistical rigor, validation requirements, reasoning standards. Binding throughout. |
| `references/01..11-*.md` | The 11 agent-role prompts, applied sequentially: Plan Maker → Plan Reviewer → Plan Review Confirmation → Plan Parser → (optional) Plan Generator → Coding → Coding Review → Implementation Review Confirmation → Criteria Checker → Stage Reflector → Summary. |
| `references/domain/` | Domain-specific extensions. Currently includes bioinformatics methodology and an interactive-mode prompt for omics work. |

## How it differs from the upstream

The upstream framework runs **separate agents in parallel processes**, each calling the LLM independently:

| Upstream component | This skill |
|---|---|
| Google ADK orchestration | `SKILL.md`'s sequential workflow |
| OpenRouter (planning/review LLM) | The same Claude playing the planning role in-session |
| Anthropic API + Claude Agent SDK (coding) | Claude.ai's native code execution tool |
| Claude Code CLI | Code execution + file tools |
| `claude-scientific-skills` (auto-cloned, 120+ skills) | User-installed Claude.ai skills |
| `.env` API keys | Not needed |

The trade-off: this version cannot run agents in parallel and lacks the upstream's MCP server integration. The benefit: it works out of the box in Claude.ai with no setup.

## Workflow at a glance

**Phase 1 — Planning** (steps 1–5)
Plan Maker drafts the analysis plan → Plan Reviewer critiques it → iterate until approved → Plan Parser converts the plan into structured stages with measurable success criteria.

**Phase 2 — Stage execution** (steps 6–10, looped per stage)
For each stage: write code → review the code and outputs → confirm clean → check success criteria against artifacts → reflect on whether the remaining plan needs to change.

**Phase 3 — Summary** (step 11)
Synthesize all stages into a comprehensive final report.

## Installation

### Option A — Install the prebuilt `.skill` file (recommended)

1. Download [`agentic-data-scientist.skill`](./agentic-data-scientist.skill) from this repo (or from the [Releases](../../releases) page).
2. In Claude.ai: **Settings → Capabilities → Skills → Upload skill**.
3. Done. The skill auto-triggers on any non-trivial data analysis request.

### Option B — Build from source

```bash
git clone https://github.com/<your-username>/agentic-data-scientist.git
cd agentic-data-scientist
zip -r agentic-data-scientist.skill agentic-data-scientist/ -x "*.DS_Store" "*__pycache__*" "*.pyc"
```

Then upload `agentic-data-scientist.skill` as in Option A.

## Triggers

The skill auto-activates on any of:

- Uploaded datasets (CSV, Parquet, FASTQ, AnnData, etc.) with a non-trivial question
- "Analyze this," "build a model," "compare these cohorts," "run differential expression"
- Multi-stage tasks (cleaning → feature engineering → modeling → evaluation → reporting)
- Benchmarking, ablations, hyperparameter sweeps with measurable success criteria
- Bioinformatics pipelines (scRNA-seq, bulk RNA-seq, variant calling, structural biology)

It does **not** activate for one-liners like "plot a histogram of column X" or "what does this code do" — those are answered directly.

## Modes

| Mode | When | Steps |
|---|---|---|
| **Orchestrated** | "Analyze this dataset and build a model" | All 11 steps |
| **Simple** | "Just fit a logistic regression on this" | Skip Phase 1, single Phase 2 loop, skip Phase 3 |
| **Interactive bioinformatics** | Conversational omics analysis | Use bioinformatics-interactive.md instead of the full loop |

When in doubt, the skill defaults to **orchestrated** — the user can say "skip the plan" and fall back to simple.

## Pairing with other skills

This skill defines methodology, not domain expertise. Pair it with:

- **`scientific-writer`** (sister skill) — once Phase 3 is done, hand the summary to scientific-writer to format it for publication.
- **`docx`/`pptx`/`xlsx`** (Claude.ai native) — for formal deliverable formats.
- **Domain skills** the user has installed (BioPython, scanpy, PyDESeq2 wrappers, etc.) — the skill recommends them when relevant but proceeds with what's installed.

## Attribution

Adapted from [K-Dense-AI/agentic-data-scientist](https://github.com/K-Dense-AI/agentic-data-scientist), released under the MIT License. The original copyright notice is preserved in [`LICENSE`](./LICENSE). For the full framework with parallel agent execution, MCP tool access, and the auto-cloned `claude-scientific-skills` library, install the upstream package via `pip install agentic-data-scientist` and configure the required API keys.

## License

MIT — see [`LICENSE`](./LICENSE).

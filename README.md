# ld-ai-workshop

A Claude Code skill for LaunchDarkly AI Configs workshops and integrations.

## What it does

Gives Claude deep knowledge of the full LaunchDarkly AI feature set so it can answer questions, generate correct code, and guide attendees through every step of an AI Configs workshop — from creating your first AI Config through running online evaluations and experiments in production.

## Trigger

Use `/ld-ai-workshop` in Claude Code. Also auto-triggers when you mention:

- LaunchDarkly AI, AI Configs, LD AI SDK
- `LDAIClient`, `completion_config`, `agent_config`, `agent_graph`
- AI judges, LD prompts, LD model configs, LD experiments for AI

## Coverage

| Area | Details |
|------|---------|
| **AI Configs** | Completion vs agent mode, variations, targeting, enable toggle |
| **Model Configs** | Provider setup, model IDs, token costs, parameter access |
| **Prompt variables** | `{{ variable }}`, `{{ ldctx.attr }}`, `{{ snippet.key }}` interpolation |
| **AI SDK** | Python, Node.js, Go — init, context building, `completion_config()`, `agent_config()` |
| **Tracker API** | All track methods, provider helpers, `LDMessage.to_dict()`, async patterns |
| **Agent Graphs** | Graph structure, `reverse_traverse`, OpenAI Agents SDK integration (Python only) |
| **Online Evals** | Judge creation, attached judges, programmatic evaluation, sampling rate |
| **Offline Evals** | Dataset format (JSONL/CSV), running evaluations in the UI |
| **Experiments** | Conversion vs numeric metrics, experiment setup, significance caveats |
| **Guarded Rollouts** | Judge-threshold-based rollout automation |
| **Monitoring** | Per-config and AI Insights dashboards |

## Reference files

```
references/
  concepts.md              — Core terminology, AI Config vs feature flags
  sdk.md                   — SDK setup, code patterns, common mistakes
  tracker.md               — Full Tracker API with provider helpers
  evals-and-experiments.md — Judges, online/offline evals, experiments
  agent-graphs.md          — Agent Graph structure and SDK traversal
evals/
  evals.json               — Test prompts for skill validation
```

## Key gotchas this skill knows about

- Python `config.messages` returns `LDMessage` objects — must call `.to_dict()` before passing to OpenAI
- Sampling rate for judges is a **percentage (0–100)**, not a decimal
- `create_judge()` is **async** in Python — must `await` it
- `track_metrics_of()` does **not** implicitly call `track_success()` — call it separately
- Node.js provider helpers are in **separate packages** (`@launchdarkly/server-sdk-ai-openai`, etc.)
- `agent_graph()` is **Python-only** — not available in Node.js
- `config.model.parameters` may be `None` — use `(config.model.parameters or {}).get(...)`
- Conversion metrics don't take `metric_value` — that's for Numeric metrics only

## Workshop flow

The companion workshop guide lives at `README.md` in the workshop project. Steps:

1. Create AI Config (completion vs agent mode)
2. Add a Model Config
3. Write variations with variable interpolation
4. Install the AI SDK
5. Call `completion_config()` and wire to your LLM
6. Track metrics with the Tracker
7. Add a second variation and compare
8. Build an Agent Graph
9. Create a Judge
10. Run Online Evaluations
11. Run an Experiment
12. Promote a winner

## Installation

Copy the `ld-ai-workshop/` directory into `~/.claude/skills/`:

```bash
cp -r ld-ai-workshop ~/.claude/skills/
```

Or clone and symlink:

```bash
git clone https://github.com/gyeutter-launchdarkly/ld-claude-ai-skill.git ~/.claude/skills/ld-ai-workshop
```

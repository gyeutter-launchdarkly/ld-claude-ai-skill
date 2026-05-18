---
name: ld-ai-workshop
description: LaunchDarkly AI Configs workshop guide and expert assistant. Deep knowledge of every LD AI feature: AI Configs (completion vs agent mode), Model Configs, prompt variations with variable interpolation and snippets, Agent Graphs for multi-agent orchestration, the AI SDK (Python/Node.js/Go), the Tracker API for metrics recording, Online Evaluations (judges), Offline Evaluations (datasets), Experiments for AI, Monitoring dashboards, Guarded Rollouts, and the Tools library. Use this skill whenever the user mentions LaunchDarkly AI, AI Configs, LD AI SDK, ai_client, LDAIClient, completion_config, agent_config, agent_graph, AI judges, LD prompts, LD model configs, LD experiments for AI, or wants help with any part of an LD AI workshop or integration. Invokes /ld-product for broader LD platform context when needed.
---

# LaunchDarkly AI Configs Workshop

Expert guide for workshops and integrations covering the full LaunchDarkly AI feature set — from creating your first AI Config through running online evaluations and experiments in production.

## Reference Files

| File | Contents |
|------|----------|
| `references/concepts.md` | Core concepts, terminology, AI Config vs feature flags |
| `references/sdk.md` | SDK setup and code patterns for Python, Node.js, Go |
| `references/tracker.md` | Full Tracker API reference for metrics recording |
| `references/evals-and-experiments.md` | Judges, online evals, offline evals, and experiments |
| `references/agent-graphs.md` | Agent Graphs structure, SDK traversal, multi-agent patterns |

**Always read the relevant reference file(s) before answering.** For workshop navigation questions, read all of them. For code generation, read `sdk.md` and `tracker.md`. For eval/experiment questions, read `evals-and-experiments.md`.

## Workshop Structure

The workshop follows this progression (also documented in the project README):

1. **Create an AI Config** — choose Completion vs Agent mode
2. **Add a Model Config** — set provider, model ID, token costs
3. **Write Variations** — prompts, variables, model params
4. **Install the AI SDK** — `launchdarkly-server-sdk-ai` / `@launchdarkly/server-sdk-ai`
5. **Call `completion_config()` / `agent_config()`** — evaluate and get the config
6. **Wire to your LLM** — use `config.messages`, `config.model.name`
7. **Track metrics** — Tracker API: tokens, latency, feedback
8. **Build an Agent Graph** — connect multiple agent AI Configs
9. **Add a Judge** — create a judge AI Config, attach or invoke programmatically
10. **Run Online Evals** — sampling, score thresholds
11. **Run an Experiment** — A/B variations, behavior metrics

## How to Help

**Code generation:** Read `references/sdk.md` first. Always generate complete, runnable examples. Include fallback values, context construction, and tracker usage — not just the `completion_config()` call.

**Concept explanation:** Read `references/concepts.md`. Use the analogy table there to relate AI Configs to things the attendee already knows.

**Eval/experiment setup:** Read `references/evals-and-experiments.md`. Be concrete — show metric key naming conventions, judge JSON output format, sampling rate configuration.

**Agent Graph questions:** Read `references/agent-graphs.md`. LD evaluates and returns the graph; your code executes it. Always clarify this.

**Debugging help:** Ask what mode (completion/agent), which SDK, what they observe vs expect. Common issues are listed at the bottom of `references/sdk.md`.

**Tracker not recording:** Most common cause — tracker created once at startup instead of once per generation. Emphasize that `create_tracker()` / `createTracker()` must be called fresh for every LLM call.

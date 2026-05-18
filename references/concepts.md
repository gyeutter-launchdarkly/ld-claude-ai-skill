# LD AI Configs — Core Concepts & Terminology

## AI Configs vs. Regular Feature Flags

| Aspect | Regular Feature Flag | AI Config |
|--------|---------------------|-----------|
| Returns | Boolean / string / number / JSON | Rich AI payload: messages, model settings, instructions, tools |
| SDK method | `variation()`, `jsonVariation()` | `completion_config()`, `agent_config()` |
| Built-in metrics | None | Tokens, latency, cost, satisfaction, error rate |
| Evaluation | None | Judge system (0.0–1.0 quality scores) |
| Monitoring | None | Dedicated per-config dashboard |
| Prompt management | None | Variables, snippets, versioning |
| Model management | None | Model config library with cost tracking |
| Call frequency | Once per render/page | Once per LLM generation |
| Provider calls | N/A | Always direct from your app — LD never proxies |

**Core principle:** LaunchDarkly evaluates targeting and returns configuration. Your code calls the model provider. LD never touches your model traffic.

---

## Two Modes — Choose at Creation (Cannot Change)

### Completion Mode
- Single-step model interaction
- Returns **messages array** (roles: system / assistant / user)
- Supports Markdown content
- Judges can be attached via UI
- Best for: chatbots, summarizers, classifiers, single-turn agents

### Agent Mode
- Multi-step workflow
- Returns **instructions** string + **tools** map
- Used as nodes in Agent Graphs
- Judges must be invoked programmatically (no UI attachment)
- Best for: autonomous agents, research agents, tool-using systems

---

## Key Terminology

| Term | Definition |
|------|-----------|
| **AI Config** | LD resource for managing LLM configurations — distinct from feature flags |
| **AI Config Key** | String identifier used in SDK calls, auto-generated from name (e.g., `my-weather-assistant`) |
| **Completion Mode** | Single-step LLM interaction using a messages array |
| **Agent Mode** | Multi-step workflow using an instructions string |
| **Variation** | One specific model + prompt combination within an AI Config |
| **Model Config** | Reusable model definition: provider, model ID, token costs, default parameters |
| **Judge** | Specialized AI Config that scores responses 0.0–1.0 |
| **Online Evaluation** | Production-traffic quality scoring via judges, at a configurable sampling rate |
| **Offline Evaluation** | Pre-deployment testing against a prepared dataset |
| **Tracker** | SDK object that records metrics for one LLM invocation — create a fresh one per generation |
| **Run ID** | Unique ID per tracker instance, ties all metrics to one specific generation event |
| **Resumption Token** | Base64 token to reconstruct a tracker across process boundaries (e.g., streaming) |
| **Prompt Snippet** | Reusable, versioned prompt text referenced as `{{ snippet.key }}` |
| **Tool** | Reusable function definition the LLM can invoke — defined in LD, executed in your code |
| **Agent Graph** | Directed graph connecting multiple agent AI Configs for multi-agent orchestration |
| **Guarded Rollout** | Gradual rollout with automated pause/revert if quality metrics drop below threshold |
| **Score Inversion** | Judge flag meaning 0.0 = good (used for toxicity-type metrics) |
| **AI Insights** | Project-level dashboard aggregating metrics across all AI Configs |
| **`$ld:ai:judge:key`** | Required prefix pattern for judge evaluation metric keys |
| **`LDFeedbackKind`** | Enum: `Positive` (thumbs up) / `Negative` (thumbs down) |

---

## Variable Interpolation

Variables in message templates / instructions use `{{ }}` syntax:

| Syntax | Source |
|--------|--------|
| `{{ variable_name }}` | Runtime variable passed in the `variables` dict to `completion_config()` |
| `{{ ldctx.email }}` | Pulled from the LDContext's `email` attribute |
| `{{ ldctx.city }}` | Any LDContext attribute by name |
| `{{ snippet.key-name }}` | Latest version of a prompt snippet |
| `{{ snippet.key-name#3 }}` | Specific version (version 3) of a snippet |

---

## Model Config Fields

**Required:**
- `name` — display name, used in UI dropdowns
- `provider` — LLM service (OpenAI, Anthropic, AWS Bedrock, etc.)
- `model ID` — must exactly match provider's identifier (`gpt-4o`, `claude-3-5-sonnet-20241022`)
- `token costs` — input and output cost per million tokens (fixed; make a new config if pricing changes)

**Optional:**
- `suggested parameters` — pre-defined with defaults, overridable per variation (e.g., `temperature`, `max_tokens`)
- `custom parameters` — additional JSON key-value pairs, always applied

---

## Privacy & Data

- LD does **not** store prompts, context attributes, or variation configuration
- LD does **not** proxy model responses or use data for training
- LD **does** store evaluation scores as numeric metrics
- Playground / offline evals: LD sends prompts to your provider using your API keys
- Private attributes work the same as regular flags — use for PII in targeting rules
- Variables injected into prompts may contain PII — developer's responsibility

---

## Targeting

Same evaluation model as feature flags:
1. **Individual targeting** — specific context keys
2. **Segment targeting** — reusable context lists
3. **Custom rules** — any context attributes, precedence, multiple context kinds

**Safety behavior:** If a targeting rule references a null/missing context attribute, that rule is skipped (not matched). This prevents safety guardrails from accidentally serving the wrong variation when data is missing.

**Guarded Rollouts vs. Experiments:** Cannot run both simultaneously on the same AI Config. Choose one.

---

## Monitoring Dashboard (per AI Config)

Updated ~every minute. Requires `track*` calls in application code.

| Metric | Source |
|--------|--------|
| Tokens (input/output) | `tracker.trackTokens()` |
| Time to generate | `tracker.trackDuration()` |
| Time to first token | `tracker.trackTimeToFirstToken()` |
| Error rate | `tracker.trackError()` |
| Costs | Token counts × model config costs |
| Satisfaction | `tracker.trackFeedback(LDFeedbackKind.Positive/Negative)` |
| Generations | `tracker.trackSuccess()` |
| Judge scores | `tracker.trackJudgeResult()` or attached judge |

---

## AI Insights (project-level)

Aggregated view across all AI Configs:
- **Trends**: time-series by AI Config, model, provider, or agent graph
- **Quick Stats**: active configs, experiments, satisfaction, costs
- **Configs table**: per-config breakdown with generations, tokens, satisfaction, latency, errors

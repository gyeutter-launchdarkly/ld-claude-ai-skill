# LD AI Evaluations & Experiments

## Two Evaluation Paths

| | Online Evaluations | Offline Evaluations |
|--|-------------------|---------------------|
| **When** | Production traffic, continuously | Pre-deployment, on demand |
| **Input** | Live user requests | Prepared dataset (CSV / JSONL) |
| **Trigger** | Automatic (sampled %) or programmatic | Manual run in LD UI |
| **Output** | Scores in Monitoring dashboard | Aggregate + row-level scores |
| **Agent mode support** | Programmatic only (no UI attachment) | Yes |
| **Goal** | Monitor quality over time | Validate before releasing |

---

## Judges — How They Work

A Judge is an AI Config of type "Judge" that evaluates one LLM output and returns a structured score.

**Judge response format (required):**
```json
{ "score": 0.85, "reasoning": "The response correctly cited..." }
```
- Score range: **0.0 – 1.0** (higher = better, unless score inversion is enabled)
- Score inversion: flip so 0.0 = good (use for toxicity-type metrics)

**Judge metric key convention:** `$ld:ai:judge:<descriptive-name>`
Examples:
- `$ld:ai:judge:factuality`
- `$ld:ai:judge:relevance`
- `$ld:ai:judge:toxicity` (with score inversion enabled)

---

## Creating a Judge (UI)

1. Create menu → AI Config → type: **Judge**
2. Name it (e.g., "Factuality Judge"), note the auto-generated key
3. **Assign a Model Config** — judges call an LLM to score responses, so they need their own model. GPT-4o-mini or claude-haiku is recommended (accurate enough, cheaper than flagship models).
4. Write the evaluation prompt in the System message:
   ```
   You are an expert evaluator. Given an input question and a model response,
   score the factual accuracy of the response.
   
   Input: {{ input }}
   Response: {{ output }}
   
   Respond ONLY with valid JSON: { "score": <0.0-1.0>, "reasoning": "<explanation>" }
   ```
4. Set **Evaluation Metric Key**: `$ld:ai:judge:factuality`
5. Enable **Score Inversion** if 0.0 should mean "good" (e.g., toxicity)

---

## Online Evaluations — Attached Judges (Completion Mode Only)

Attach a judge to a variation in the UI for automatic sampling:

1. Open variation in AI Config editor
2. Click **"+ Attach judge"**
3. Select the judge AI Config
4. Set **sampling percentage** — enter a whole number (e.g., `10` = score 10% of requests, `100` = every request). Do NOT enter `0.1` for 10% — the field expects 0–100.
5. Save variation

The SDK will automatically invoke the judge for sampled requests. Your application code doesn't change — the judge runs transparently. Each evaluated response sends an additional request to your model provider using the judge's model config.

**Limitation:** Cannot attach judges to agent-mode AI Configs via UI. Use programmatic evaluation instead.

---

## Online Evaluations — Programmatic (Any Mode)

For agent mode, or when you need custom control over sampling:

### Python
```python
import asyncio
from ldai import AIJudgeConfigDefault

async def evaluate_response(input_text, output_text, tracker):
    # create_judge is async in Python
    judge = await ai_client.create_judge(
        "my-factuality-judge",   # judge AI Config key
        context,
        AIJudgeConfigDefault(enabled=False),
    )

    if judge and judge.enabled:
        result = await judge.evaluate(input_text, output_text)
        if result.sampled and result.success:
            print(f"Score: {result.score}")        # 0.0–1.0
            print(f"Reasoning: {result.reasoning}")
            tracker.track_judge_result(result)     # send to LD monitoring

# asyncio.run() for plain scripts; use `await evaluate_response(...)` inside async frameworks
asyncio.run(evaluate_response(input_text, output_text, tracker))
```

### Node.js
```typescript
// Note: createJudge signature may vary — check SDK changelog for current API
const judge = await aiClient.createJudge('my-factuality-judge', context, { enabled: false });

if (judge) {
  const result = await judge.evaluate(inputText, outputText);
  if (result.sampled && result.success) {
    tracker.trackJudgeResult(result);
  }
}
```

---

## Judge Scores in Monitoring

After judge scores are being recorded via `track_judge_result()` or attached judges, they appear in the **Monitoring tab** alongside latency, cost, and satisfaction metrics.

Judge scores can also be used as:
- **Threshold triggers** in Guarded Rollouts (e.g., pause rollout if factuality drops below 0.7)
- **Goal metrics** in Experiments (measure whether variation A or B has higher factuality)

---

## Offline Evaluations

### Dataset Format

**JSONL** (recommended):
```jsonl
{"input": "What is the price of the Pro plan?", "expected_output": "$99/month"}
{"input": "How do I reset my password?", "expected_output": "Go to Settings → Account → Reset Password", "variables": {"lang": "en"}, "context": "User has basic plan", "metadata": {"category": "account"}}
```

**CSV** (also accepted):
```csv
input,expected_output
"What is the price?","$99/month"
"How to reset password?","Go to Settings → Account"
```

### Running an Offline Evaluation (UI)

1. **AI → Library → Datasets** → upload your JSONL/CSV file
2. LD validates format and computes a hash → status becomes "ready"
3. Open your AI Config → **Evaluations tab** → **"Run evaluation"**
4. Select the variation to test
5. Select the dataset
6. Choose evaluation criteria (one or more judges, or built-in criteria)
7. Click **Run**
8. LD generates one model output per row, runs each through the judge, displays aggregate + row-level scores

---

## Experiments for AI

### What Experiments Measure (vs. Monitoring)

- **Monitoring** → LLM performance: token usage, latency, error rate, judge scores
- **Experiments** → User behavior: clicks, conversions, form completions, custom events

### Setting Up an Experiment

1. **Create metrics** — custom events tracked via LaunchDarkly SDK:
   ```python
   # Conversion metric — just fire the event, no metric_value needed
   ldclient.get().track('suggestion-accepted', context)

   # Numeric metric — include metric_value (e.g., latency, score)
   ldclient.get().track('response-latency-ms', context, metric_value=342.0)
   ```
   
   **Common mistake:** Do NOT pass `metric_value` to a Conversion event. `metric_value` is only for Numeric metrics. Passing it to a Conversion metric produces unexpected results.

2. **Create the metric in LD UI:**
   - Experiments → Metrics → "Create metric"
   - Choose type: Conversion (for click/accept events) or Numeric (for measured quantities)
   - Set the event key (must match exactly what your code tracks — case-sensitive)
   
3. **Configure the experiment:**
   - Open AI Config → **Experiments tab** → "Create experiment"
   - Add your metric(s)
   - Set variation split percentages (e.g., 50/50 for A/B)
   - Choose statistical method: **Bayesian** or **Frequentist**
   
4. **Start the experiment** — targeting rules are updated automatically
   
5. **Monitor results** — Experiments tab shows per-variation metric performance, statistical significance, and recommended winner

### Metric Types

| Type | Use case | Example event key |
|------|----------|------------------|
| Conversion | Did the user take an action? | `copy-accepted`, `thumbs-up` |
| Numeric | Measure a quantity | `time-on-page`, `words-accepted` |
| Page view | Did the user visit a URL? | (URL pattern based) |
| Warehouse-native | Snowflake, Redshift, BigQuery | (data warehouse metric) |

### Important Constraints

- Cannot run a **Guarded Rollout** and an **Experiment** on the same AI Config simultaneously
- Cannot change a snippet version on a variation that's in an active experiment
- Experiment traffic is a subset of the variation's targeting traffic

---

## Guarded Rollouts for AI

An alternative to experiments when you want to roll out a new variation safely, with automated quality-based guardrails.

### How It Works

1. Set a **judge metric** threshold (e.g., factuality must stay ≥ 0.75)
2. Set a **rollout schedule** (e.g., 10% → 25% → 50% → 100% over 4 days)
3. LD monitors judge scores; if score drops below threshold, rollout **pauses automatically**
4. Review and either resume or revert in the UI

### When to Use Guarded Rollout vs. Experiment

| | Guarded Rollout | Experiment |
|--|----------------|------------|
| Goal | Safe deployment | Measure impact |
| Metric | LLM quality (judges) | User behavior |
| Traffic | Gradually increases | Fixed split |
| Decision | Automated (threshold-based) | Human (statistical significance) |
| Duration | Until 100% or revert | Fixed run duration |

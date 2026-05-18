# LD AI Tracker API Reference

The Tracker is the mechanism for recording AI execution metrics back to LaunchDarkly. **Create a fresh tracker for every LLM call** — never reuse one across requests.

```python
# Python — get tracker from config
tracker = config.create_tracker()

# Node.js — get tracker from config
const tracker = aiConfig.createTracker();
```

---

## Full Tracker Method Reference

### Success / Error

```python
tracker.track_success()    # Python — call once per successful generation
tracker.track_error()      # Python — call on failure; blocks further success/error calls
```
```typescript
tracker.trackSuccess();    // Node.js
tracker.trackError();      // Node.js
```

### Timing

```python
# Python
tracker.track_duration(duration_ms)
tracker.track_duration(duration_ms, graph_key="my-graph-key")   # for agent graphs
tracker.track_time_to_first_token(ms)                           # for streaming
```
```typescript
// Node.js
tracker.trackDuration(durationMs);
tracker.trackTimeToFirstToken(durationMs);

// Auto-measure async function duration:
const result = await tracker.trackDurationOf(async () => {
  return await openai.chat.completions.create({...});
});
```

### Tokens

```python
# Python — manual
from ldai import LDTokenUsage
tracker.track_tokens(LDTokenUsage(total=1500, input=1000, output=500))
tracker.track_tokens(token_usage, graph_key="my-graph-key")
```
```typescript
// Node.js — manual
import { LDTokenUsage } from '@launchdarkly/server-sdk-ai';
tracker.trackTokens({ total: 1500, input: 1000, output: 500 });
```

### User Feedback

```python
from ldai import LDFeedbackKind
tracker.track_feedback(LDFeedbackKind.Positive)   # thumbs up
tracker.track_feedback(LDFeedbackKind.Negative)   # thumbs down
```
```typescript
import { LDFeedbackKind } from '@launchdarkly/server-sdk-ai';
tracker.trackFeedback({ kind: LDFeedbackKind.Positive });
```

### Judge Results (Online Evaluations)

```python
# Python — after programmatic judge evaluation
tracker.track_judge_result(result)
```
```typescript
// Node.js
tracker.trackJudgeResult(result);
```

### Tool Calls (for agent mode)

```typescript
// Node.js
tracker.trackToolCall('search_web');
tracker.trackToolCalls(['search_web', 'read_file', 'write_file']);
```

---

## Provider Auto-Extraction Helpers

These wrappers handle timing + token extraction in one call.

### Python — generic wrapper
The extractor function receives the provider response and returns an `LDAIMetrics`-compatible object. The exact import path varies by SDK version — use the OpenAI helper package when possible; fall back to manual tracking (`track_tokens` + `track_duration`) if your provider isn't supported:

```python
from ldai import LDTokenUsage

def my_metrics_extractor(response):
    # Return a dict or object with a 'tokens' field matching LDTokenUsage
    return {"tokens": LDTokenUsage(
        total=response.usage.total_tokens,
        input=response.usage.prompt_tokens,
        output=response.usage.completion_tokens,
    )}

result = tracker.track_metrics_of(my_metrics_extractor, lambda: provider.call(...))
tracker.track_success()
```

### Python — OpenAI (via helper package)
```bash
pip install launchdarkly-server-sdk-ai-openai
```
```python
from ldai_openai import get_ai_metrics_from_response

# config.messages returns LDMessage objects — convert to dicts
messages = config.messages or []
result = tracker.track_metrics_of(
    get_ai_metrics_from_response,
    lambda: openai_client.chat.completions.create(
        model=config.model.name,
        messages=[m.to_dict() for m in messages],
    )
)
# track_metrics_of extracts tokens/timing but does NOT call track_success
tracker.track_success()
```

### Python — Bedrock Converse
```python
response = bedrock_client.converse(...)
tracker.track_bedrock_converse_metrics(response)
tracker.track_success()
```

### Node.js — OpenAI (separate package)
```bash
npm install @launchdarkly/server-sdk-ai-openai
```
```typescript
import { getAIMetricsFromResponse } from '@launchdarkly/server-sdk-ai-openai';

const response = await tracker.trackMetricsOf(
  getAIMetricsFromResponse,
  () => openai.chat.completions.create({
    model: aiConfig.model?.name ?? 'gpt-4o',
    messages: aiConfig.messages || [],
    temperature: (aiConfig.model?.parameters?.temperature as number) ?? 0.7,
  })
);
tracker.trackSuccess();
```

### Node.js — Vercel AI SDK (separate package)
```bash
npm install @launchdarkly/server-sdk-ai-vercel
```
```typescript
import { getAIMetricsFromResponse } from '@launchdarkly/server-sdk-ai-vercel';

const result = await tracker.trackMetricsOf(
  getAIMetricsFromResponse,
  () => generateText({
    model: openai('gpt-4o'),
    messages: aiConfig.messages || [],
  })
);
tracker.trackSuccess();
```

### Node.js — Bedrock Converse
```typescript
// Bedrock helpers may be in @launchdarkly/server-sdk-ai or a separate package
// check SDK changelog for current import path
const response = await bedrockClient.send(new ConverseCommand({...}));
tracker.trackBedrockConverseMetrics(response);
tracker.trackSuccess();
```

---

## Cross-Process Tracking (Resumption Token)

When a generation spans multiple processes or async steps (e.g., a streaming response handled by a different worker), use the resumption token to reconstruct the tracker.

```typescript
// Process 1: serialize the tracker state
const token = tracker.resumptionToken;
// Store token in session, database, or pass in response headers

// Process 2: reconstruct and continue tracking
const resumedTracker = aiClient.resumeTracking(token);
resumedTracker.trackSuccess();
```

---

## Tracker Introspection

```typescript
// Get config metadata tied to this tracker
const data = tracker.getTrackData();
// { configKey: "my-ai-config-key", modelName: "gpt-4o", providerName: "openai" }

// Get compiled summary of all recorded metrics
const summary = tracker.getSummary();
```

---

## Complete End-to-End Pattern (Python, OpenAI)

```python
import time
import ldclient
import openai
from ldclient import Context
from ldclient.config import Config
from ldai import LDAIClient, AICompletionConfigDefault, LDFeedbackKind, LDTokenUsage

# One-time setup
ldclient.set_config(Config("YOUR_SDK_KEY"))
ai_client = LDAIClient(ldclient.get())
openai_client = openai.OpenAI(api_key="YOUR_OPENAI_KEY")

def generate_response(user_id: str, user_question: str, user_liked: bool = None) -> str:
    context = Context.builder(user_id).kind("user").build()
    
    # Evaluate AI Config — once per generation
    config = ai_client.completion_config(
        'support-assistant',
        context,
        AICompletionConfigDefault(enabled=False),
        { 'question': user_question }
    )
    
    if not config.enabled:
        return "Service temporarily unavailable."
    
    tracker = config.create_tracker()  # fresh tracker per call
    start = time.time()
    
    try:
        # config.messages returns LDMessage objects — convert to dicts for OpenAI
        messages = config.messages or []
        response = openai_client.chat.completions.create(
            model=config.model.name,
            messages=[m.to_dict() for m in messages],
        )
        
        elapsed_ms = int((time.time() - start) * 1000)
        answer = response.choices[0].message.content
        
        tracker.track_tokens(LDTokenUsage(
            total=response.usage.total_tokens,
            input=response.usage.prompt_tokens,
            output=response.usage.completion_tokens,
        ))
        tracker.track_duration(elapsed_ms)
        tracker.track_success()
        
        # Record user feedback if provided
        if user_liked is True:
            tracker.track_feedback(LDFeedbackKind.Positive)
        elif user_liked is False:
            tracker.track_feedback(LDFeedbackKind.Negative)
        
        return answer
        
    except Exception as e:
        tracker.track_error()
        raise
```

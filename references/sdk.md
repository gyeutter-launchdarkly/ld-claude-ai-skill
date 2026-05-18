# LD AI SDK — Setup & Code Patterns

## Installation

### Python
```bash
pip install launchdarkly-server-sdk launchdarkly-server-sdk-ai
# Optional provider helpers:
pip install launchdarkly-server-sdk-ai-openai   # get_ai_metrics_from_response
```

### Node.js / TypeScript
```bash
npm install @launchdarkly/node-server-sdk @launchdarkly/server-sdk-ai
```

### Go
```bash
go get github.com/launchdarkly/go-server-sdk/v7
go get github.com/launchdarkly/go-server-sdk/ldai
```

---

## Client Initialization

### Python
```python
import ldclient
from ldclient import Context
from ldclient.config import Config
from ldai import LDAIClient, AICompletionConfigDefault, AIAgentConfigDefault

ldclient.set_config(Config("YOUR_SERVER_SDK_KEY"))
ai_client = LDAIClient(ldclient.get())
```

### Node.js
```typescript
import { init } from '@launchdarkly/node-server-sdk';
import { initAi } from '@launchdarkly/server-sdk-ai';

const ldClient = init('YOUR_SERVER_SDK_KEY');
await ldClient.waitForInitialization({ timeout: 10 });
const aiClient = initAi(ldClient);
```

### Go
```go
import (
    ld "github.com/launchdarkly/go-server-sdk/v7"
    "github.com/launchdarkly/go-server-sdk/ldai"
)

client, _ := ld.MakeClient("YOUR_SERVER_SDK_KEY", 5*time.Second)
aiClient, err := ldai.NewClient(client)
```

---

## Building a Context

```python
# Python — single context
context = Context.builder("user-key-abc123") \
    .kind("user") \
    .set("email", "sandy@example.com") \
    .set("plan", "enterprise") \
    .set("region", "us-west-2") \
    .build()

# Python — multi-context
context = Context.multi_builder() \
    .add(Context.builder("user-key").kind("user").set("email", "sandy@example.com").build()) \
    .add(Context.builder("org-key").kind("organization").set("tier", "enterprise").build()) \
    .build()
```

```typescript
// Node.js
import { LDContext } from '@launchdarkly/node-server-sdk';

const context: LDContext = {
  kind: 'user',
  key: 'user-key-abc123',
  email: 'sandy@example.com',
  plan: 'enterprise',
};
```

---

## Completion Config (single-step, messages-based)

### Python
```python
from ldai import AICompletionConfigDefault

# IMPORTANT: call once per generation, NOT once at startup
config = ai_client.completion_config(
    'my-ai-config-key',    # AI Config key from LD UI
    context,               # LDContext
    AICompletionConfigDefault(enabled=False),  # fallback if flag off / SDK error
    {                      # runtime variables for {{ var }} interpolation
        'user_question': 'What is the weather today?',
        'location': 'San Francisco',
    }
)

if config.enabled:
    tracker = config.create_tracker()   # fresh tracker per generation
    
    # config.messages returns LDMessage objects — convert to dicts for OpenAI
    messages = config.messages or []
    # Guard against parameters being None if no model params were configured
    params = config.model.parameters or {}
    response = openai_client.chat.completions.create(
        model=config.model.name,           # e.g., "gpt-4o"
        messages=[m.to_dict() for m in messages],
        # Access model params explicitly — don't spread config.model.parameters;
        # it may contain internal LD fields that OpenAI will reject
        temperature=params.get('temperature', 0.7),
        max_tokens=params.get('max_tokens', 1024),
    )
    tracker.track_success()
```

### Node.js
```typescript
import OpenAI from 'openai';
import { LDAIConfig } from '@launchdarkly/server-sdk-ai';

const openai = new OpenAI({ apiKey: 'YOUR_OPENAI_KEY' });

const aiConfig: LDAIConfig = await aiClient.completionConfig(
  'my-ai-config-key',
  context,
  { enabled: false },
  { userQuestion: 'What is the weather today?', location: 'San Francisco' }
);

if (aiConfig.enabled) {
  const tracker = aiConfig.createTracker();  // fresh per generation
  
  const response = await openai.chat.completions.create({
    model: aiConfig.model?.name ?? 'gpt-4o',
    messages: aiConfig.messages || [],
    // Access parameters explicitly — don't spread aiConfig.model.parameters
    temperature: (aiConfig.model?.parameters?.temperature as number) ?? 0.7,
  });
  tracker.trackSuccess();
}
```

### What `config.messages` looks like (after SDK interpolation)

In **Node.js**, messages are plain objects you can pass directly:
```json
[
  { "role": "system", "content": "You are a weather assistant for San Francisco." },
  { "role": "user", "content": "What is the weather today?" }
]
```

In **Python**, messages are `LDMessage` objects — call `.to_dict()` before passing to OpenAI:
```python
messages=[m.to_dict() for m in (config.messages or [])]
```

---

## Agent Config (multi-step, instructions-based)

### Python
```python
from ldai import AIAgentConfigDefault

agent = ai_client.agent_config(
    'my-agent-key',
    context,
    AIAgentConfigDefault(enabled=False),
    { 'parameters': some_runtime_params }
)

if agent.enabled:
    tracker = agent.create_tracker()
    
    # agent.instructions — the instructions string
    # agent.model.name   — model identifier
    # agent.tools        — dict of tool name → { description, schema }
    
    # Build your agent however your framework requires.
    # If your framework uses async, wrap this in an async function and await:
    my_agent = MyAgentFramework(
        instructions=agent.instructions,
        model=agent.model.name,
        tools=agent.tools,
    )
    result = my_agent.run(user_input)  # use await if running inside async context
    tracker.track_success()
```

### Multiple agent configs in one call (Python)
```python
from ldai import AIAgentConfigRequest, AIAgentConfigDefault

agents = ai_client.agent_configs([
    AIAgentConfigRequest(
        key="email-summarizer",
        default=AIAgentConfigDefault(enabled=False),
        variables={"tone": "professional"}
    ),
    AIAgentConfigRequest(
        key="action-extractor",
        default=AIAgentConfigDefault(enabled=False),
    ),
], context)
```

---

## Provider-Specific Metric Helpers

### Python — OpenAI (recommended)
```bash
pip install launchdarkly-server-sdk-ai-openai
```
```python
from ldai_openai import get_ai_metrics_from_response

config = ai_client.completion_config('my-key', context, fallback, variables)

if config.enabled:
    tracker = config.create_tracker()
    messages = config.messages or []
    # track_metrics_of wraps the call, auto-measures time and extracts token usage
    completion = tracker.track_metrics_of(
        get_ai_metrics_from_response,
        lambda: openai_client.chat.completions.create(
            model=config.model.name,
            messages=[m.to_dict() for m in messages],
        )
    )
    # track_metrics_of extracts tokens/timing but does NOT auto-call track_success
    tracker.track_success()
```

### Python — Bedrock
```python
tracker.track_bedrock_converse_metrics(bedrock_response)
tracker.track_success()
```

### Node.js — provider helpers (separate packages)
```bash
# Each provider has its own package:
npm install @launchdarkly/server-sdk-ai-openai
npm install @launchdarkly/server-sdk-ai-vercel    # Vercel AI SDK
npm install @launchdarkly/server-sdk-ai-langchain  # LangChain
```

```typescript
// OpenAI — auto-extract tokens + timing
import { getAIMetricsFromResponse } from '@launchdarkly/server-sdk-ai-openai';
import { LDFeedbackKind } from '@launchdarkly/server-sdk-ai';

const tracker = aiConfig.createTracker();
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

---

## User Feedback (Thumbs Up / Down)

```python
# Python
from ldai import LDFeedbackKind
tracker.track_feedback(LDFeedbackKind.Positive)   # thumbs up
tracker.track_feedback(LDFeedbackKind.Negative)   # thumbs down
```

```typescript
// Node.js
import { LDFeedbackKind } from '@launchdarkly/server-sdk-ai';
tracker.trackFeedback({ kind: LDFeedbackKind.Positive });
```

---

## Common Mistakes & Fixes

| Symptom | Cause | Fix |
|---------|-------|-----|
| Python: OpenAI raises "dict expected" / "unhashable type" on messages | `config.messages` returns `LDMessage` objects, not plain dicts | Convert: `[m.to_dict() for m in (config.messages or [])]` |
| Metrics not showing in dashboard | Tracker created once at startup | Call `create_tracker()` / `createTracker()` once per LLM generation |
| Generations metric is 0 despite successful calls | `track_metrics_of` doesn't auto-call `track_success()` | Call `tracker.track_success()` explicitly after `track_metrics_of` |
| Node.js: `getAIMetricsFromResponse` not found | Provider helpers are in separate packages | `npm install @launchdarkly/server-sdk-ai-openai` |
| Variables not interpolated | Passing variables to wrong argument | 4th argument to `completion_config()` is the variables dict |
| `config.enabled` is always false | AI Config not enabled in UI or targeting misconfigured | Enable the AI Config toggle AND ensure default rule serves a variation |
| OpenAI rejects extra parameters | Spreading `config.model.parameters` passes LD-internal fields to the API | Access params individually: `(config.model.parameters or {}).get('temperature', 0.7)` |
| Model not found error from provider | Wrong model ID in Model Config | Model ID must exactly match provider's identifier (`gpt-4o`, not `GPT-4o`) |
| Judge scores not appearing | Wrong metric key prefix | Metric key must start with `$ld:ai:judge:` |
| `agentGraph` not a function (Node.js) | Agent graphs are Python-only | Use individual `agentConfig()` calls per node in Node.js |
| Context attributes not in prompt | Wrong interpolation syntax | Use `{{ ldctx.attribute_name }}` not `{{ attribute_name }}` for context attrs |

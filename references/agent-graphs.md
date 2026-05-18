# LD Agent Graphs — Multi-Agent Orchestration

## What Agent Graphs Are

> **SDK availability:** Agent Graphs are currently **Python-only**. The Node.js SDK does not yet have an `agentGraph()` method. Node.js users can still use individual `agentConfig()` calls per node and orchestrate them manually.

An Agent Graph is a directed graph where each **node** is an agent-mode AI Config and each **edge** defines how output flows from one agent to another.

**Critical:** LaunchDarkly evaluates the graph definition and returns it to your code. Your code handles:
- Invoking the model for each node
- Managing state between nodes
- Following edges
- Termination conditions

LD never executes the graph or calls any model. This is the same principle as AI Configs generally — LD returns configuration, your application acts on it.

---

## Graph Structure

| Element | Description |
|---------|-------------|
| **Root Node** | Exactly one starting point; all other nodes reachable from here |
| **Node** | References a specific agent AI Config (with its key) |
| **Edge** | Directed connection from one node to another |
| **Handoff Data** | Optional JSON object on each edge — carries context from one agent to the next |

### Constraints

- Exactly one root node required
- All referenced AI Configs must exist and be in agent mode
- All nodes must be reachable from root
- Each source node can have at most one edge to any given target node (no duplicate edges)
- No cycles allowed (directed acyclic graph)

---

## Creating an Agent Graph (UI)

1. Create menu → **Agent Graph** (or AI → Agent Graphs → "Create graph")
2. Enter name + key (e.g., `support-triage-graph`)
3. **Add nodes** — click "+" to add a node, select an existing agent AI Config
4. **Mark root** — right-click a node → "Set as root"
5. **Add edges** — drag from one node's output port to another node's input port
6. **Configure handoff data** — click an edge to add a JSON schema for what passes between agents
7. Save

---

## SDK Usage — Python

### Basic traversal
```python
from ldai.client import LDAIClient
from ldclient import Context

ai_client = LDAIClient(client)
context = Context.builder("user-key").build()

# Fetch and evaluate the graph
agent_graph = ai_client.agent_graph("support-triage-graph", context)

if not agent_graph.is_enabled():
    # graph is off or SDK fallback — handle gracefully
    return fallback_response()

# Standard traversal: root first, then children
def build_agent(node, ctx):
    node_config = node.get_config()     # agent AI Config for this node
    node_edges = node.get_edges()       # outgoing edges
    
    # Build your agent using the node's instructions + model
    return MyAgent(
        name=node_config.key,
        instructions=node_config.instructions,
        model=node_config.model.name,
        # Pass handoff data to next agents if using OpenAI Agents SDK or similar
    )

root_agent = agent_graph.traverse(fn=build_agent)
result = await run_agent(root_agent, user_message)
```

### Reverse traversal (children before parents)
```python
# Use reverse_traverse when children must be instantiated before parents
# (required for OpenAI Agents SDK handoff pattern where parent holds child references)

def build_agent_with_handoffs(node, ctx):
    node_config = node.get_config()
    node_edges = node.get_edges()
    
    # ctx already has child agents built (reverse order)
    handoff_agents = [ctx[edge.target_config] for edge in node_edges]
    
    return Agent(
        name=node_config.key,
        instructions=node_config.instructions,
        handoffs=handoff_agents,    # OpenAI Agents SDK pattern
    )

root_agent = agent_graph.reverse_traverse(fn=build_agent_with_handoffs)
result = await Runner.run(root_agent, "Triage this support ticket: ...")
```

---

## Complete OpenAI Agents SDK Integration (Python)

```python
import ldclient
from ldclient import Context
from ldclient.config import Config
from ldai.client import LDAIClient
from agents import Agent, Runner  # OpenAI Agents SDK

# Setup
ldclient.set_config(Config("YOUR_SDK_KEY"))
ai_client = LDAIClient(ldclient.get())

async def run_support_triage(user_id: str, ticket: str) -> str:
    context = Context.builder(user_id).kind("user").build()
    
    # Evaluate the graph definition from LD
    agent_graph = ai_client.agent_graph("support-triage-graph", context)

    if not agent_graph.is_enabled():
        return "Service temporarily unavailable."
    
    # Build agents bottom-up (children first, then parents with handoffs)
    def build(node, ctx):
        cfg = node.get_config()
        child_agents = [ctx[e.target_config] for e in node.get_edges()]
        return Agent(
            name=cfg.key,
            instructions=cfg.instructions,
            model=cfg.model.name,
            handoffs=child_agents,
        )
    
    root = agent_graph.reverse_traverse(fn=build)
    result = await Runner.run(root, ticket)
    return result.final_output
```

---

## Graph-Level Metric Tracking

When tracking metrics for agents within a graph, include the `graph_key` parameter so LD can attribute metrics to the correct graph in monitoring.

### Python
```python
tracker = agent.create_tracker()

tracker.track_success(graph_key="support-triage-graph")
tracker.track_duration(elapsed_ms, graph_key="support-triage-graph")
tracker.track_tokens(token_usage, graph_key="support-triage-graph")
tracker.track_tool_calls(["search_kb", "create_ticket"], graph_key="support-triage-graph")
```

### Node.js
```typescript
tracker.trackSuccess();   // graph_key not available in all Node SDK versions yet
tracker.trackDuration(elapsedMs);
tracker.trackToolCalls(['search_kb', 'create_ticket']);
```

---

## Monitoring Agent Graphs

**Graph Tab** on the AI Config page:
- Visual representation of the workflow
- Per-node metrics: invocations, latency, errors, tool calls

**Monitoring Tab** → select "Agent graph" view:
- Time-series analysis with node-level breakdowns
- Compare node performance across the graph

**AI Insights → Trends** → group by "Agent graph":
- Cross-graph performance comparison

---

## Design Patterns

### Linear Pipeline
```
[Intake Agent] → [Classification Agent] → [Resolution Agent]
```
Good for: document processing, multi-step analysis

### Fan-Out (Root with Multiple Specialists)
```
            [Billing Agent]
[Router] →  [Technical Agent]
            [Account Agent]
```
Good for: support triage, intent classification + routing

### Review Pattern
```
[Generator Agent] → [Critic Agent] → [Refiner Agent]
```
Good for: code generation with review, content with quality check

---

## Handoff Data Example

Configure on each edge in the LD UI. The JSON schema defines what context passes from one agent to the next:

```json
{
  "ticket_id": "string",
  "classification": "string",
  "priority": "number",
  "customer_tier": "string"
}
```

Your code extracts this from the `node.get_edges()` and passes it to the next agent's context.

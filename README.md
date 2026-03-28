# Agents & Agentic Design Patterns

This repository collects notes on how major AI platforms define **AI agents**, and how **Anthropic** describes **agentic systems**—including composable **workflow patterns** and **autonomous agents**. Use it as a conceptual map, not a vendor-specific tutorial.

---

## What is an “agent”? (by platform)

Different vendors use the same word for slightly different emphases. Below is how each typically frames an agent—aligned with their public documentation and product positioning.

### Microsoft (Azure AI / Microsoft Foundry)

Microsoft describes an **AI agent** as an application that uses a **large language model (LLM)** to reason about user requests and take **autonomous actions** to fulfill them—beyond a chat-only model that only returns text. In practice, an agent is often summarized as three pillars:

| Pillar | Role |
|--------|------|
| **Model** | Reasoning and language |
| **Instructions** | Goals, constraints, tone, safety |
| **Tools** | Data access and actions (search, APIs, files, enterprise connectors, etc.) |

**Foundry Agent Service** (and related docs) position agents as deployable, governable systems with runtime, identity, observability, and integration into Microsoft 365 and Teams—while the *definition* of “agent” stays “LLM + instructions + tools that can act over multiple steps.”

- Learn more: [Foundry Agent Service overview](https://learn.microsoft.com/azure/ai-foundry/agents/overview)

---

### Hugging Face (open-source stack, e.g. `smolagents`)

In the Hugging Face ecosystem, **agents** are often introduced as **multi-step systems** that follow a **Reason + Act** loop (commonly associated with **ReAct**): the model proposes a step, calls a **tool**, observes the result, and repeats until the task is done.

Hugging Face tooling stresses:

- **Tools** as first-class objects (name, description, typed inputs, implementation) so the model can choose and invoke them reliably.
- **Minimal frameworks** in libraries like **smolagents**—small code surface, model-agnostic (Hub models, APIs, local inference).
- Agent flavors such as **code-writing agents** vs **JSON tool-calling agents**, depending on how tool use is represented.

- Learn more: [smolagents documentation](https://huggingface.co/docs/smolagents)

---

### Google (Vertex AI Agent Builder / ADK / Gemini)

Google Cloud’s **Vertex AI Agent Builder** is a suite for building, deploying, and governing agents in production. Agents are presented as systems that combine **Gemini (or other models)** with **tools**, **data**, **session memory**, and **runtime** services (e.g. **Agent Engine**).

**Agent Development Kit (ADK)** frames agent development as close to normal software development: composable agents and tools in Python, integration with Google’s stack, and paths from low-code (**Agent Designer**) to code-first agents.

- Learn more: [Vertex AI Agent Builder overview](https://cloud.google.com/products/agent-builder)

---

### Anthropic (Claude, MCP, engineering guidance)

Anthropic uses “agent” in two layered ways:

1. **Broadly:** any **agentic system**—from fixed orchestration to autonomous loops.
2. **Precisely:** an **agent** is a system where the **LLM dynamically directs its own process and tool use**, rather than following only predefined code paths.

They explicitly contrast this with **workflows** (orchestration largely in code). This distinction drives their **design patterns** (see below).

- Learn more: [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) (Dec 2024)

---

### AWS (Amazon Bedrock Agents, AgentCore, Strands)

AWS describes **Bedrock Agents** as **autonomous** components that use **foundation models** plus **APIs and data** to interpret requests, decompose work, retrieve context, and **invoke actions** (e.g. through **action groups** and **knowledge bases**, often with **Lambda** behind APIs).

The emphasis is on **orchestration** across models, enterprise systems, and conversation—managed scaling, security, and integration with the AWS ecosystem. **Strands Agents SDK** is another AWS-oriented path for building agents (also referenced in Anthropic’s engineering post as an example framework).

- Learn more: [Amazon Bedrock Agents](https://aws.amazon.com/bedrock/agents/), [How Bedrock Agents work](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-how.html)

---

## Anthropic: workflows vs agents

From [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents):

| Concept | Meaning |
|--------|---------|
| **Workflows** | LLMs and tools are orchestrated through **predefined code paths** (predictable, good for well-defined tasks). |
| **Agents** | The **LLM dynamically directs** its own steps and tool usage (flexible, higher trust and cost). |

```mermaid
flowchart LR
  subgraph Workflows["Workflows (programmatic orchestration)"]
    W1[Fixed steps / routers in code]
  end
  subgraph Agents["Agents (model-directed control)"]
    A1[Model decides next tool or step]
  end
  User([User / task]) --> W1
  User --> A1
```

**When to use which:** Anthropic recommends the **simplest** solution first (often a single strong prompt + retrieval). Add **workflows** for predictable pipelines; add **agents** when step count and path are **hard to prespecify** and you accept **latency, cost, and risk** tradeoffs.

---

## Anthropic: building block — the augmented LLM

The base pattern is an **LLM augmented** with **retrieval**, **tools**, and **memory**, with a clean interface (Anthropic also points to **Model Context Protocol (MCP)** as one way to standardize tool access).

```mermaid
flowchart TB
  LLM[LLM]
  R[Retrieval]
  T[Tools]
  M[Memory]
  LLM <--> R
  LLM <--> T
  LLM <--> M
```

---

## Anthropic: five workflow patterns

These are **composable** patterns for production systems—not a mandatory stack. Names and descriptions follow Anthropic’s post.

### 1. Prompt chaining

Sequential steps: each call consumes the previous output; optional **gates** (checks) between steps.

```mermaid
flowchart LR
  A[Step A] --> B[Step B]
  B --> G{Gate / check}
  G -->|ok| C[Step C]
  G -->|fix path| B
```

**Fit:** Tasks that decompose cleanly into fixed subtasks (e.g. draft → review → translate).

---

### 2. Routing

Classify input and send it to a **specialized** downstream prompt, model, or tool path.

```mermaid
flowchart TB
  In([Input]) --> R[Router / classifier]
  R --> P1[Path 1]
  R --> P2[Path 2]
  R --> P3[Path 3]
```

**Fit:** Distinct categories with different prompts or tools (e.g. billing vs technical support).

---

### 3. Parallelization

Two flavors: **sectioning** (independent subtasks in parallel) and **voting** (multiple attempts aggregated).

```mermaid
flowchart TB
  In([Input]) --> L1[LLM branch 1]
  In --> L2[LLM branch 2]
  In --> L3[LLM branch 3]
  L1 --> Agg[Aggregate / vote / merge]
  L2 --> Agg
  L3 --> Agg
```

**Fit:** Speed via parallelism, or higher confidence via diverse checks (e.g. guardrails + answer, or multiple reviewers).

---

### 4. Orchestrator–workers

A **central** model **decomposes** the task, assigns **worker** calls, and **synthesizes** results (subtasks are **not** all fixed up front).

```mermaid
flowchart TB
  In([Task]) --> O[Orchestrator LLM]
  O --> W1[Worker]
  O --> W2[Worker]
  O --> W3[Worker]
  W1 --> S[Synthesize]
  W2 --> S
  W3 --> S
```

**Fit:** Complex tasks where the plan depends on the input (e.g. multi-file coding, multi-source research).

---

### 5. Evaluator–optimizer

One component **generates**, another **evaluates** and feeds back until quality criteria are met.

```mermaid
flowchart LR
  Gen[Generator LLM] --> Eval[Evaluator LLM]
  Eval -->|needs improvement| Gen
  Eval -->|done| Out([Output])
```

**Fit:** Clear rubric and iterative improvement helps (e.g. translation polish, multi-hop search until “enough evidence”).

---

## Anthropic: autonomous agent (loop)

**Agents** in the narrow sense: the model plans and acts in a loop, using **tool results** (and similar **environment feedback**) as ground truth, with optional human checkpoints.

```mermaid
flowchart TB
  U([User goal]) --> P[Plan / reason]
  P --> T[Tool or action]
  T --> E[Environment / APIs / tests]
  E --> P
  P --> H{Human checkpoint?}
  H -->|yes| U
  H -->|no| Done([Stop: done or max steps])
```

**Fit:** Open-ended tasks where the path length and steps are **not** known in advance; requires **sandboxing**, **tests/guardrails**, and **tool design** (Anthropic stresses **agent–computer interface** quality—clear tool docs, good parameter names, poka-yoke).

---

## Summary principles (Anthropic)

1. Prefer **simple** solutions until metrics justify complexity.  
2. Prefer **transparency** in planning when users must trust the system.  
3. Invest in **tools** as seriously as UI: descriptions, examples, and edge cases.  

---

## References

| Source | Link |
|--------|------|
| Anthropic — Building effective agents | https://www.anthropic.com/engineering/building-effective-agents |
| Microsoft — Foundry agents overview | https://learn.microsoft.com/azure/ai-foundry/agents/overview |
| Hugging Face — smolagents | https://huggingface.co/docs/smolagents |
| Google — Vertex AI Agent Builder | https://cloud.google.com/products/agent-builder |
| AWS — Bedrock Agents | https://aws.amazon.com/bedrock/agents/ |

---

## Agents vs workflow patterns (Anthropic framing)

Anthropic separates **agentic systems** into two families. The **workflow patterns** above (prompt chaining, routing, parallelization, orchestrator–workers, evaluator–optimizer) are **workflows**: you (the developer) still define **how** steps connect—via code, routers, and fixed or semi-fixed graphs. The **augmented LLM** is the shared building block; workflows **compose** it in predictable paths.

An **agent** (in the narrow sense) is different: the **same** LLM **decides** what to do next—which tool, whether to stop, when to ask the user—across many turns. There is no fully known path at build time; you supply **tools**, **guardrails**, and **stopping rules**, not a complete script.

| Dimension | **Workflow patterns** | **Agent** |
|-----------|-------------------------|-----------|
| **Who controls the path?** | Your code (orchestration, branches, loops you wrote) | The model (dynamic plan + tool choices) |
| **Predictability** | Higher: steps are designed in advance | Lower: path emerges at runtime |
| **Latency & cost** | Usually easier to bound | Often higher (many turns, retries) |
| **Best when** | Tasks decompose into known shapes (pipelines, specialists, eval loops) | Steps and count are **open-ended** (e.g. deep coding, exploratory research) |
| **Risk** | Failures are more localized to a step | Errors can compound across turns |

```mermaid
flowchart LR
  subgraph WF["Workflow patterns"]
    direction TB
    C[Your orchestration code]
    C --> L1[LLM call]
    C --> L2[LLM call]
  end
  subgraph AG["Agent"]
    direction TB
    M[LLM decides next action]
    M --> T[Tool / env]
    T --> M
  end
```

Workflow patterns can be **combined** with agents (for example, a router workflow that sometimes hands off to an autonomous agent for one branch). Start with the **simplest** pattern that meets your metrics; add an **agent** only when a fixed workflow cannot specify the process.

---

*This README is an educational synthesis. For product behavior, quotas, and APIs, always refer to the official documentation for the service you use.*

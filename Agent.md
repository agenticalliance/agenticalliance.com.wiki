# What Is an AI Agent?

There is no single agreed definition of an "AI agent". Vendors, researchers and journalists use the term differently. This page collects the main definitions, sourced to their originals, so readers can compare them.

## At a glance

| Source | Core idea |
|---|---|
| [Anthropic](#anthropic) | Agents are LLMs that *dynamically direct* their own processes and tool use. Workflows follow predefined code paths. |
| [Hugging Face](#hugging-face-smolagents) | Agency is a *spectrum*: the more LLM output controls program flow, the more agentic the system. |
| [Microsoft](#microsoft) | Agents are specialised, task-focused systems, distinct from general-purpose assistants. |
| [Salesforce](#salesforce) | Agents understand and respond to requests without human intervention. Classified into six types. |
| [TechCrunch](#techcrunch) | The term is ambiguous and lacks a universally accepted definition. |

## Common threads

Most definitions agree on some combination of:

- **Autonomy:** the system decides what to do next rather than following a fixed script.
- **Tool use:** it acts on the world through APIs, code execution, browsers or other tools.
- **Goal-directedness:** it pursues an objective over multiple steps, not a single response.
- **Feedback loops:** it observes the results of its actions and adjusts.

---

## Definitions

### Anthropic

In [*Building Effective Agents*](https://www.anthropic.com/engineering/building-effective-agents), Anthropic groups both kinds of system under the umbrella term **agentic systems**, and draws an architectural line between:

- **Workflows:** systems where LLMs and tools are orchestrated through *predefined code paths*.
- **Agents:** systems where LLMs *dynamically direct their own processes and tool usage*, keeping control over how they accomplish tasks. They may operate autonomously over extended periods.

The post recommends starting with the simplest solution and adding agentic complexity only when it demonstrably improves outcomes.

### Hugging Face (smolagents)

From the [smolagents announcement](https://huggingface.co/blog/smolagents):

> AI Agents are programs where LLM outputs control the workflow.

Under this definition agency is not binary. It lies on a **continuous spectrum** that depends on how much control the LLM has over program flow. At one end are simple processors whose output has no effect on control flow. At the other are multi-step agents that choose which tools to call and when to stop.

![Levels of agency, from the smolagents blog post](https://github.com/user-attachments/assets/aa016413-64d1-4f0d-a072-e50a176e53c7)

### Microsoft

Microsoft [distinguishes agents from AI assistants](https://news.microsoft.com/source/features/ai/ai-agents-what-they-are-and-how-theyll-change-the-way-we-work/):

- **Agents** are specialised systems tailored to specific tasks, described as "the new apps for an AI-powered world".
- **Assistants** support general activities such as drafting emails ([source](https://azure.microsoft.com/en-us/blog/ai-agents-at-work-the-new-frontier-in-business-automation/)).

### Salesforce

Salesforce [defines AI agents](https://www.salesforce.com/agentforce/what-are-ai-agents/#what) broadly as systems that can understand and respond to customer inquiries without human intervention. It classifies them into six types, drawing on classical AI taxonomy, including **simple reflex agents** and **utility-based agents**.

### TechCrunch

TechCrunch's [*No one knows what the hell an AI agent is*](https://techcrunch.com/2025/03/14/no-one-knows-what-the-hell-an-ai-agent-is/) (March 2025) documents the ambiguity of the term across the industry, and notes that there is no universally accepted definition.

---

## Related terms

### "Agentic AI moment"

By analogy with the "ChatGPT moment", an **agentic AI moment** is an event where an AI system unexpectedly shows significant autonomy and resourcefulness. Its competence, creativity or problem-solving goes beyond what users expected ([source](https://aman.ai/primers/ai/agents/)).

---

**See also:** [[Frameworks]] · [[Protocols]]

*Last reviewed: October 2026*

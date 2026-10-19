# What Is an AI Agent?

There is no single agreed definition of an "AI agent". Vendors, researchers, standards bodies and journalists use the term differently, and the meaning has shifted as large language models (LLMs) gained reliable tool use. Since 2024 most practitioner definitions have converged on a narrower idea: an LLM that chooses and calls tools in a loop until a goal is met. This page collects the main definitions, sourced to their originals, then describes the levels of autonomy, the core architecture and the common design patterns. For terminology, see the [Glossary](Glossary).

## At a glance

| Source | Core idea |
|---|---|
| [Simon Willison](#simon-willison) (2025) | "An LLM agent runs tools in a loop to achieve a goal." |
| [OpenAI](#openai) (2025) | Agents are systems that independently accomplish tasks on the user's behalf. An LLM controls workflow execution. |
| [Anthropic](#anthropic) (2024–2026) | Agents are LLMs that *dynamically direct* their own processes and tool use. Workflows follow predefined code paths. |
| [LangChain](#langchain) (2024) | An agent uses an LLM to decide the control flow of an application. Systems are more or less "agentic". |
| [Andrew Ng](#andrew-ng) (2024) | "Agentic" is an adjective: systems can be agentic to different degrees. |
| [Hugging Face](#hugging-face-smolagents) (2024) | Agency is a *spectrum*: the more LLM output controls program flow, the more agentic the system. |
| [Google](#google) (2024–2025) | An application that tries to achieve a goal by observing the world and acting on it with tools. |
| [IBM](#ibm) | A system that autonomously performs tasks by designing its own workflow with available tools. |
| [AWS](#aws) | Software that interacts with its environment, collects data and acts independently towards set goals. |
| [Microsoft](#microsoft) | Agents are specialised, task-focused systems, distinct from general-purpose assistants. |
| [Salesforce](#salesforce) | Agents understand and respond to requests without human intervention. Classified into six types. |
| [Russell & Norvig](#russell--norvig) (classical) | Anything that perceives its environment through sensors and acts on it through actuators. |
| [ISO/IEC 22989](#isoiec-22989) | An automated entity that senses and responds to its environment and takes actions to achieve its goals. |
| [NIST CAISI](#nist-caisi) (2026) | At least one generative model plus scaffolding software that gives it tools to take discretionary actions. |
| [EU AI Act](#eu-ai-act) | No separate definition of "agent". Agents fall under the general "AI system" definition. |
| [TechCrunch](#techcrunch) (2025) | The term is ambiguous and lacks a universally accepted definition. |

## Common threads

Most definitions agree on some combination of:

- **Autonomy:** the system decides what to do next rather than following a fixed script.
- **Tool use:** it acts on the world through APIs, code execution, browsers or other tools.
- **Goal-directedness:** it pursues an objective over multiple steps, not a single response.
- **Feedback loops:** it observes the results of its actions and adjusts.
- **A stopping condition:** it recognises when the task is done, or hands control back to a human when it cannot continue.

Definitions disagree mainly on two points. The first is whether "agent" is a *category* (a system either is or is not an agent) or a *degree* (systems are more or less agentic). The second is whether a system that follows predefined code paths with LLM steps (a "workflow") counts as an agent.

## How the definition has evolved

| Period | Dominant usage | Representative sources |
|---|---|---|
| 1990s–2010s | **Classical AI agent:** any entity that perceives and acts in an environment. Includes thermostats, robots and software bots. | [Russell & Norvig](https://aima.cs.berkeley.edu/); [Wooldridge & Jennings (1995)](https://doi.org/10.1017/S0269888900008122); [Franklin & Graesser (1996)](https://doi.org/10.1007/BFb0013570) |
| 2023 | **LLM-based autonomous agent:** an LLM as the "brain", plus planning, memory and tool modules. Popularised by experimental autonomous loops. | [Weng (2023)](https://lilianweng.github.io/posts/2023-06-23-agent/); [Wang et al. (2023)](https://arxiv.org/abs/2308.11432); [CoALA](https://arxiv.org/abs/2309.02427) |
| 2024 | **Agentic spectrum:** argue less about what counts as an agent and more about how much control the LLM has. Workflows and agents are distinguished. | [Ng](https://www.deeplearning.ai/the-batch/issue-253/); [LangChain](https://www.langchain.com/blog/what-is-an-agent); [Anthropic](https://www.anthropic.com/engineering/building-effective-agents); [smolagents](https://huggingface.co/blog/smolagents) |
| 2025 | **Tools in a loop:** with reliable tool calling and reasoning models, the term converges on a model calling tools in a loop. Attention moves to context engineering, evaluation and governance. | [OpenAI guide](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf); [Willison](https://simonwillison.net/2025/Sep/18/agents/); [Anthropic, context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) |
| 2026 | **Harness and long-running agents:** the model is treated as one part of a system with a harness, a sandbox and durable session state. Standards bodies begin to scope agents for security and interoperability. | [Anthropic, harness design](https://www.anthropic.com/engineering/harness-design-long-running-apps); [Anthropic, Managed Agents](https://www.anthropic.com/engineering/managed-agents); [NIST CAISI RFI](https://www.nist.gov/news-events/news/2026/01/caisi-issues-request-information-about-securing-ai-agent-systems) |

---

## Definitions: industry and practitioners

### Simon Willison

In [*I think "agent" may finally have a widely enough agreed upon definition to be useful jargon now*](https://simonwillison.net/2025/Sep/18/agents/) (September 2025), Willison adopts a deliberately narrow technical definition:

> An LLM agent runs tools in a loop to achieve a goal.

The model requests tool calls, the harness runs them, and the results are fed back to the model. The loop ends when a goal is reached, and the goal may be set by a user or by another LLM (as with sub-agents). Short-term memory is the accumulated conversation in the loop, and long-term memory can be added as further tools. Willison explicitly rejects the separate sense of "agents" as replacements for human staff.

### OpenAI

OpenAI's [*A practical guide to building agents*](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) (2025) defines:

> Agents are systems that independently accomplish tasks on your behalf.

The guide says that applications which use LLMs but do not let them control workflow execution, such as simple chatbots, single-turn LLMs or sentiment classifiers, are not agents. An agent uses an LLM to manage workflow execution and make decisions, recognises when a workflow is complete, and can halt and transfer control back to the user on failure. It selects tools dynamically within defined guardrails. The guide names three core components: **model**, **tools** and **instructions**. It describes a while-loop that runs until an exit condition is met, and two orchestration families: single-agent systems, and multi-agent systems using a *manager* pattern (agents as tools) or a *decentralised* pattern (handoffs between peers).

Earlier, OpenAI's governance paper [*Practices for Governing Agentic AI Systems*](https://openai.com/index/practices-for-governing-agentic-ai-systems/) (Shavit et al., December 2023) treated **agenticness** as a matter of degree: how far a system can adaptably achieve complex goals in complex environments with limited direct supervision.

### Anthropic

In [*Building Effective Agents*](https://www.anthropic.com/engineering/building-effective-agents) (December 2024), Anthropic groups both kinds of system under the umbrella term **agentic systems**, and draws an architectural line between:

- **Workflows:** systems where LLMs and tools are orchestrated through *predefined code paths*.
- **Agents:** systems where LLMs *dynamically direct their own processes and tool usage*, keeping control over how they accomplish tasks. They may operate autonomously over extended periods.

The post recommends starting with the simplest solution and adding agentic complexity only when it demonstrably improves outcomes. Its building block is the **augmented LLM**: a model with retrieval, tools and memory.

Later Anthropic posts move the emphasis from the model to the system around it:

- [*Building agents with the Claude Agent SDK*](https://claude.com/blog/building-agents-with-the-claude-agent-sdk) (September 2025) describes the agent loop as "gather context -> take action -> verify work -> repeat", and refers to the **agent harness** that powers Claude Code.
- [*Effective context engineering for AI agents*](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) (September 2025) treats context as a finite resource to be curated across the loop. See [context engineering](Glossary#c).
- [*Scaling Managed Agents: Decoupling the brain from the hands*](https://www.anthropic.com/engineering/managed-agents) (April 2026) splits an agent into the **brain** (the model and its harness, "the loop that calls Claude and routes Claude's tool calls"), the **hands** (sandboxes and tools that perform actions) and the **session** ("the append-only log of everything that happened").

### LangChain

LangChain's [*What is an agent?*](https://www.langchain.com/blog/what-is-an-agent) (originally by Harrison Chase, 2024) defines:

> An AI agent is a system that uses a large language model to decide the control flow of an application.

It argues that the useful question is not whether something is an agent but **how agentic** it is: "How agentic the system is depends on how much control flow the model owns." It describes a ladder running from hand-written code, through a single LLM call, a chain and a router, to a state machine and finally a fully autonomous agent.

### Andrew Ng

In a [June 2024 letter in *The Batch*](https://www.deeplearning.ai/the-batch/issue-253/), Andrew Ng argued that "it would be more useful to think of systems as being agent-like to different degrees", and that the adjective **agentic** lets people discuss such systems without arguing over which ones are "true" agents. His earlier series on [agentic design patterns](https://www.deeplearning.ai/the-batch/how-agents-can-improve-llm-performance/) (March 2024) named four patterns: reflection, tool use, planning and multi-agent collaboration.

### Hugging Face (smolagents)

From the [smolagents announcement](https://huggingface.co/blog/smolagents) (December 2024):

> AI Agents are programs where LLM outputs control the workflow.

Under this definition agency is not binary. It lies on a **continuous spectrum** that depends on how much control the LLM has over program flow. At one end are simple processors whose output has no effect on control flow. At the other are multi-step agents that choose which tools to call and when to stop.

![Levels of agency, from the smolagents blog post](https://github.com/user-attachments/assets/aa016413-64d1-4f0d-a072-e50a176e53c7)

### Google

Google's [*Agents* whitepaper](https://www.kaggle.com/whitepaper-agents) (2024) describes a generative AI agent as an application that attempts to achieve a goal by observing the world and acting on it with the tools at its disposal. It names three components: the **model**, **tools** and an **orchestration layer** that manages reasoning, planning and memory. The follow-up [*Introduction to Agents*](https://www.kaggle.com/whitepaper-introduction-to-agents) whitepaper (November 2025) keeps that split and adds a taxonomy of agentic systems (see [Levels of autonomy](#levels-and-spectrum-of-autonomy)). Google Cloud's explainer [*What are AI agents?*](https://cloud.google.com/discover/what-are-ai-agents) is aimed at a general audience.

### IBM

IBM's [*What are AI agents?*](https://www.ibm.com/think/topics/ai-agents) begins: "An artificial intelligence (AI) agent is a system that autonomously performs tasks", by designing workflows with the tools available to it.

### AWS

AWS's [*What are AI agents?*](https://aws.amazon.com/what-is/ai-agents/) describes an AI agent as "a software program that can interact with its environment", collect data and use it to perform self-directed tasks towards predetermined goals. Humans set the goals and the agent chooses the actions.

### Microsoft

Microsoft [distinguishes agents from AI assistants](https://news.microsoft.com/source/features/ai/ai-agents-what-they-are-and-how-theyll-change-the-way-we-work/):

- **Agents** are specialised systems tailored to specific tasks, described as "the new apps for an AI-powered world".
- **Assistants** support general activities such as drafting emails ([source](https://azure.microsoft.com/en-us/blog/ai-agents-at-work-the-new-frontier-in-business-automation/)).

### Salesforce

Salesforce [defines AI agents](https://www.salesforce.com/agentforce/what-are-ai-agents/) broadly as systems that can understand and respond to customer inquiries without human intervention. It classifies them into six types, drawing on classical AI taxonomy, including **simple reflex agents** and **utility-based agents**.

### TechCrunch

TechCrunch's [*No one knows what the hell an AI agent is*](https://techcrunch.com/2025/03/14/no-one-knows-what-the-hell-an-ai-agent-is/) (March 2025) documents the ambiguity of the term across the industry, and notes that there is no universally accepted definition.

---

## Definitions: academic

### Russell & Norvig

The standard textbook, [*Artificial Intelligence: A Modern Approach*](https://aima.cs.berkeley.edu/), defines an agent as "anything that can be viewed as perceiving its environment through sensors and acting upon that environment through actuators". It frames AI as the study of *rational agents* and introduces the agent types that vendor taxonomies still borrow: simple reflex, model-based reflex, goal-based, utility-based and learning agents. Under this definition a thermostat is an agent, so it does not single out LLM systems.

### Wooldridge & Jennings

[*Intelligent Agents: Theory and Practice*](https://doi.org/10.1017/S0269888900008122) (1995) proposed a "weak notion of agency" built on four properties: **autonomy**, **social ability**, **reactivity** and **pro-activeness**. Multi-agent systems research grew out of this tradition. See [multi-agent system](https://en.wikipedia.org/wiki/Multi-agent_system).

### Franklin & Graesser

[*Is it an Agent, or just a Program?*](https://doi.org/10.1007/BFb0013570) (1996) defines an autonomous agent as a system situated within and part of an environment, which senses that environment and acts on it over time, in pursuit of its own agenda and so as to affect what it senses in the future.

### LLM-agent surveys and frameworks

- Lilian Weng, [*LLM Powered Autonomous Agents*](https://lilianweng.github.io/posts/2023-06-23-agent/) (2023): agent = LLM + planning + memory + tool use. Widely cited as the first clear decomposition.
- Wang et al., [*A Survey on Large Language Model based Autonomous Agents*](https://arxiv.org/abs/2308.11432) (2023): a unified framework of profile, memory, planning and action modules.
- Sumers et al., [*Cognitive Architectures for Language Agents* (CoALA)](https://arxiv.org/abs/2309.02427) (2023): describes language agents in terms of modular memory, a structured action space and a decision-making procedure, drawing on cognitive science.
- Chan et al., [*Harms from Increasingly Agentic Algorithmic Systems*](https://arxiv.org/abs/2302.10329) (2023): treats agency as a matter of degree along underspecification, directness of impact, goal-directedness and long-term planning.
- Kasirzadeh & Gabriel, [*Characterizing AI Agents for Alignment and Governance*](https://arxiv.org/abs/2504.21848) (2025): profiles agents along four dimensions: autonomy, efficacy, goal complexity and generality.

---

## Definitions: standards and regulation

### ISO/IEC 22989

[ISO/IEC 22989:2022](https://www.iso.org/standard/74296.html) (*Artificial intelligence concepts and terminology*) defines an AI agent as an "automated entity that senses and responds to its environment and takes actions to achieve its goals". The definition is close to the classical one and covers far more than LLM systems.

### NIST CAISI

NIST's Center for AI Standards and Innovation (CAISI) issued a [request for information on securing AI agent systems](https://www.nist.gov/news-events/news/2026/01/caisi-issues-request-information-about-securing-ai-agent-systems) in January 2026 ([Federal Register notice](https://www.federalregister.gov/documents/2026/01/08/2026-00206/request-for-information-regarding-security-considerations-for-artificial-intelligence-agents)). It states that "AI agent systems consist of at least one generative AI model and scaffolding software that equips the model with tools to take a range of discretionary actions". It followed this with an AI Agent Standards Initiative in February 2026. As of October 2026 no final NIST standard or guideline on agents has been published.

### EU AI Act

The EU AI Act does not define "AI agent". Agents fall under the general definition of an [AI system in Article 3(1)](https://artificialintelligenceact.eu/article/3/): a machine-based system "designed to operate with varying levels of autonomy" that "infers, from the input it receives, how to generate outputs such as predictions, content, recommendations, or decisions that can influence physical or virtual environments". Obligations depend on the use case's risk category and, for the underlying model, on the general-purpose AI model rules, not on whether the system is called an agent.

---

## Levels and spectrum of autonomy

Several frameworks grade systems by how much they decide and act without a human. They differ in what they measure. Some measure **control flow** (how much of the program the model decides), and others measure the **human's role** (how much oversight a person keeps).

| Framework | Levels (lowest to highest) | Measures |
|---|---|---|
| [Hugging Face smolagents](https://huggingface.co/blog/smolagents) (2024) | Simple processor; router; tool caller; multi-step agent; multi-agent system | How much LLM output controls program flow |
| [LangChain](https://www.langchain.com/blog/what-is-an-agent) (2024) | Hand-written code; single LLM call; chain; router; state machine; autonomous agent | How much control flow the model owns |
| [Mitchell et al., *Fully Autonomous AI Agents Should Not be Developed*](https://arxiv.org/abs/2502.02649) (Hugging Face, 2025) | Builds on the smolagents scale up to "fully autonomous" agents that write and run their own code beyond predefined constraints | Control flow, paired with risk. Argues risk to people rises with autonomy and recommends keeping human control |
| [Feng, McDonald & Zhang, *Levels of Autonomy for AI Agents*](https://arxiv.org/abs/2506.12469) ([Knight Institute](https://knightcolumbia.org/content/levels-of-autonomy-for-ai-agents-1), 2025) | L1 operator; L2 collaborator; L3 consultant; L4 approver; L5 observer | The user's role. Treats autonomy as a design choice separate from capability, and proposes "autonomy certificates" |
| [Morris et al., *Levels of AGI*](https://arxiv.org/abs/2311.02462) (Google DeepMind, 2023) | No AI; AI as a tool; consultant; collaborator; expert; agent | Human–AI interaction paradigm, kept separate from capability levels |
| [Google, *Introduction to Agents*](https://www.kaggle.com/whitepaper-introduction-to-agents) (2025) | Level 0 core reasoning system (model alone); Level 1 connected problem-solver (with tools); Level 2 strategic problem-solver (planning and context engineering); Level 3 collaborative multi-agent system; Level 4 self-evolving system | System capability and composition |
| [Anthropic](https://www.anthropic.com/engineering/building-effective-agents) (2024) | Augmented LLM; workflows (chaining, routing, parallelisation, orchestrator–workers, evaluator–optimiser); autonomous agents | Whether code paths are predefined or chosen by the model |

The common analogy is the SAE levels of driving automation, but no framework has become a standard for AI agents.

---

## Core architecture

Most current descriptions decompose an agent into the same few parts, though the names vary.

| Component | Role | Sources |
|---|---|---|
| **Model** | The LLM (often a [reasoning model](Glossary#r)) that interprets the goal, decides the next action and judges when to stop. | [OpenAI](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf); [Google](https://www.kaggle.com/whitepaper-agents) |
| **Instructions** | The system prompt, policies and project files (for example [AGENTS.md](https://agents.md/)) that define behaviour and constraints. | [OpenAI](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) |
| **Tools** | Functions, APIs, code execution, browsers or whole computers that the model can call, increasingly exposed through [MCP](Protocols). Tool design is described as an "agent–computer interface". | [Anthropic, writing tools](https://www.anthropic.com/engineering/writing-tools-for-agents); [SWE-agent](https://arxiv.org/abs/2405.15793) |
| **Memory** | Short-term memory is the context window and conversation history. Long-term memory is external storage (files, databases, vector stores) read and written through tools. | [Weng](https://lilianweng.github.io/posts/2023-06-23-agent/); [CoALA](https://arxiv.org/abs/2309.02427) |
| **Planning and reasoning** | Decomposing a goal into steps, choosing among them and revising the plan after observations. It can be implicit in the model or explicit in the harness. | [Weng](https://lilianweng.github.io/posts/2023-06-23-agent/); [Ng, planning](https://www.deeplearning.ai/the-batch/agentic-design-patterns-part-4-planning/) |
| **Harness (orchestration layer)** | The loop that calls the model, executes tool calls, manages context (including compaction), enforces permissions and guardrails, and decides when the run ends. | [Anthropic, Managed Agents](https://www.anthropic.com/engineering/managed-agents); [Anthropic, long-running harnesses](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) |
| **Environment** | What the agent acts on and observes: a sandboxed file system and shell, a browser, external services, or other agents. Results come back as observations. | [Russell & Norvig](https://aima.cs.berkeley.edu/); [Anthropic, sandboxing](https://www.anthropic.com/engineering/claude-code-sandboxing) |

A minimal agent is therefore a loop: the harness sends the model its instructions and context; the model either answers or requests tool calls; the harness runs the tools in the environment and appends the results; the loop repeats until the model stops, a limit is hit, or a human intervenes.

---

## Common design patterns

| Pattern | Description | Sources |
|---|---|---|
| **ReAct** | Interleaves reasoning traces with actions and observations, so the model thinks, acts, observes and repeats. Most tool-calling agents are descendants of this pattern. | [Yao et al. (2022)](https://arxiv.org/abs/2210.03629) |
| **Tool use** | The model emits structured calls to external functions and receives the results. This is the basic agentic capability. | [Toolformer](https://arxiv.org/abs/2302.04761); [MRKL](https://arxiv.org/abs/2205.00445); [Ng](https://www.deeplearning.ai/the-batch/how-agents-can-improve-llm-performance/) |
| **Prompt chaining** | Fixed sequence of LLM calls, each processing the previous output, with optional programmatic checks between steps. | [Anthropic](https://www.anthropic.com/engineering/building-effective-agents) |
| **Routing** | A classifier step (LLM or code) sends each input to a specialised prompt, tool or model. | [Anthropic](https://www.anthropic.com/engineering/building-effective-agents) |
| **Parallelisation** | Independent subtasks run simultaneously (sectioning), or the same task runs several times and results are aggregated (voting). | [Anthropic](https://www.anthropic.com/engineering/building-effective-agents); [self-consistency](https://arxiv.org/abs/2203.11171) |
| **Plan-and-execute** | A planner produces an explicit multi-step plan, executors carry out the steps, and the plan is revised as needed. It reduces calls to the large model and makes behaviour easier to inspect. | [Plan-and-Solve](https://arxiv.org/abs/2305.04091); [ReWOO](https://arxiv.org/abs/2305.18323); [LangChain](https://blog.langchain.com/planning-agents/) |
| **Reflection** | The model critiques its own output or trajectory and retries, sometimes keeping the critique as memory for later attempts. | [Reflexion](https://arxiv.org/abs/2303.11366); [Self-Refine](https://arxiv.org/abs/2303.17651); [Ng](https://www.deeplearning.ai/the-batch/agentic-design-patterns-part-2-reflection/) |
| **Evaluator–optimiser** | One model generates and a separate model evaluates against criteria in a loop. Anthropic's 2026 work found that separating generation from evaluation outperforms self-grading for long tasks. | [Anthropic (2024)](https://www.anthropic.com/engineering/building-effective-agents); [Anthropic (2026)](https://www.anthropic.com/engineering/harness-design-long-running-apps) |
| **Orchestrator–workers** | A lead model breaks a task down dynamically, delegates subtasks to worker agents (sub-agents), each with its own context, and synthesises their results. | [Anthropic, multi-agent research](https://www.anthropic.com/engineering/multi-agent-research-system); [OpenAI manager pattern](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) |
| **Handoffs (decentralised)** | Peer agents transfer control of the conversation to one another, each specialised for a domain. | [OpenAI](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf); [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/handoffs/) |
| **Multi-agent collaboration** | Several agents with distinct roles converse or debate to solve a task, as in role-playing and software-team simulations. | [AutoGen](https://arxiv.org/abs/2308.08155); [CAMEL](https://arxiv.org/abs/2303.17760); [Ng](https://www.deeplearning.ai/the-batch/agentic-design-patterns-part-5-multi-agent-collaboration/) |
| **Human-in-the-loop** | The agent pauses for approval before high-risk or irreversible actions, or escalates when it is stuck. | [OpenAI](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf); [Feng et al.](https://arxiv.org/abs/2506.12469) |

Practitioner guidance from these sources is consistent: start with a single LLM call or a simple workflow, add a single agent with tools when the path cannot be predicted, and move to multiple agents only when one agent's context or tools become unmanageable. See [Frameworks](Frameworks) for implementations.

---

## Related terms

### "Agentic AI moment"

By analogy with the "ChatGPT moment", an **agentic AI moment** is an event where an AI system unexpectedly shows significant autonomy and resourcefulness. Its competence, creativity or problem-solving goes beyond what users expected ([source](https://aman.ai/primers/ai/agents/)).

### Workflow versus agent

Following [Anthropic](https://www.anthropic.com/engineering/building-effective-agents) and [OpenAI](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf), a **workflow** follows predefined code paths with LLM calls at fixed points, while an **agent** lets the model choose the path. Many production systems combine the two. Further terms are defined in the [Glossary](Glossary).

---

**See also:** [Glossary](Glossary) · [Frameworks](Frameworks) · [Protocols](Protocols) · [Models](Models) · [Agent Applications](Applications) · [Evaluation](Evaluation) · [Learning](Learning)

*Last reviewed: October 2026*

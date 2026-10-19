# Learning Resources

A reading and study path for agentic AI: the papers that defined the field, the practitioner essays that shape how agents are built today, free courses, books, and places to keep up. Papers are grouped by theme and ordered roughly chronologically within each group; years are those of the first arXiv version. For definitions of terms used here see the [Glossary](Glossary); for software see [Frameworks](Frameworks) and [Agent Applications](Applications); for benchmarks see [Evaluation](Evaluation).

## Where to start

If you read only five things, these give a sound working model of what an agent is and how to build one:

1. [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) (Anthropic, 2024): workflows versus agents, and the common composable patterns.
2. [LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/) (Lilian Weng, 2023): planning, memory and tool use, with the research behind each.
3. [ReAct](https://arxiv.org/abs/2210.03629) (2022): the reason-then-act loop that almost every agent runtime still uses.
4. [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) (Anthropic, 2025): managing what goes into the model's context over a long task.
5. [12-Factor Agents](https://github.com/humanlayer/12-factor-agents) (HumanLayer, 2025): engineering principles for putting LLM-driven software into production.

## Foundational papers

### Reasoning and acting

| Paper | Year | Contribution | Links |
|---|---|---|---|
| WebGPT | 2021 | Fine-tuned GPT-3 to browse the web with text commands and cite sources; an early tool-using agent | [arXiv:2112.09332](https://arxiv.org/abs/2112.09332) |
| Chain-of-Thought Prompting | 2022 | Showed that prompting for intermediate reasoning steps markedly improves multi-step reasoning | [arXiv:2201.11903](https://arxiv.org/abs/2201.11903) |
| Self-Consistency | 2022 | Samples several reasoning paths and takes the majority answer, improving chain-of-thought reliability | [arXiv:2203.11171](https://arxiv.org/abs/2203.11171) |
| MRKL Systems | 2022 | Proposed routing between an LLM and external modules (calculators, APIs, knowledge bases); a precursor of tool-calling agents | [arXiv:2205.00445](https://arxiv.org/abs/2205.00445) |
| ReAct | 2022 | Interleaves reasoning traces with actions and observations; the basic loop of most agent frameworks | [arXiv:2210.03629](https://arxiv.org/abs/2210.03629) |
| Reflexion | 2023 | Agents write verbal self-critiques after failures and keep them in memory to improve on later attempts | [arXiv:2303.11366](https://arxiv.org/abs/2303.11366) |
| Self-Refine | 2023 | A single model iteratively generates, critiques and revises its own output without extra training | [arXiv:2303.17651](https://arxiv.org/abs/2303.17651) |
| Tree of Thoughts | 2023 | Generalises chain-of-thought to a search over branching reasoning steps with self-evaluation and backtracking | [arXiv:2305.10601](https://arxiv.org/abs/2305.10601) |
| Language Agent Tree Search (LATS) | 2023 | Combines Monte Carlo tree search with LLM reasoning, acting and reflection | [arXiv:2310.04406](https://arxiv.org/abs/2310.04406) |
| Cognitive Architectures for Language Agents (CoALA) | 2023 | A conceptual framework for agents in terms of memory, action space and decision procedure, drawing on cognitive science | [arXiv:2309.02427](https://arxiv.org/abs/2309.02427) |

### Tool use

| Paper | Year | Contribution | Links |
|---|---|---|---|
| Toolformer | 2023 | A model teaches itself when and how to call APIs through self-supervised annotation | [arXiv:2302.04761](https://arxiv.org/abs/2302.04761) |
| HuggingGPT | 2023 | An LLM acts as controller that plans tasks and dispatches them to specialist models on Hugging Face | [arXiv:2303.17580](https://arxiv.org/abs/2303.17580) |
| Gorilla | 2023 | Fine-tuned model for accurate API calls, with retrieval over documentation; introduced APIBench | [arXiv:2305.15334](https://arxiv.org/abs/2305.15334) |
| ToolLLM | 2023 | Training and evaluation framework for tool use across more than 16,000 real REST APIs (ToolBench) | [arXiv:2307.16789](https://arxiv.org/abs/2307.16789) |
| CodeAct (Executable Code Actions) | 2024 | Argues for Python code as the agent's action space instead of JSON tool calls, improving success rates | [arXiv:2402.01030](https://arxiv.org/abs/2402.01030) |

### Memory and context

| Paper | Year | Contribution | Links |
|---|---|---|---|
| Generative Agents | 2023 | Simulated town of agents with memory streams, reflection and planning that produced believable social behaviour | [arXiv:2304.03442](https://arxiv.org/abs/2304.03442) |
| MemGPT | 2023 | Treats the context window like operating-system memory, paging information in and out of external storage; basis of Letta | [arXiv:2310.08560](https://arxiv.org/abs/2310.08560) |
| A-MEM | 2025 | Agentic memory that organises notes into an evolving, linked structure inspired by Zettelkasten | [arXiv:2502.12110](https://arxiv.org/abs/2502.12110) |
| Mem0 | 2025 | Production-oriented long-term memory layer that extracts, consolidates and retrieves salient facts | [arXiv:2504.19413](https://arxiv.org/abs/2504.19413) |
| Agentic Context Engineering (ACE) | 2025 | Treats contexts as evolving "playbooks" that are generated, reflected on and curated to improve agents without weight updates | [arXiv:2510.04618](https://arxiv.org/abs/2510.04618) |
| Recursive Language Models | 2025 | Lets a model recursively call itself over pieces of a very long input held in an environment, rather than reading it all at once | [arXiv:2512.24601](https://arxiv.org/abs/2512.24601) |

### Embodied and open-ended agents

| Paper | Year | Contribution | Links |
|---|---|---|---|
| Voyager | 2023 | Lifelong-learning Minecraft agent with an automatic curriculum and a growing library of code skills | [arXiv:2305.16291](https://arxiv.org/abs/2305.16291) |
| AlphaEvolve | 2025 | Evolutionary coding agent (Google DeepMind) that improves algorithms by iteratively mutating and evaluating code | [arXiv:2506.13131](https://arxiv.org/abs/2506.13131) |
| Darwin Gödel Machine | 2025 | Self-improving coding agent that rewrites its own code and keeps an archive of variants, validated on coding benchmarks | [arXiv:2505.22954](https://arxiv.org/abs/2505.22954) |

### Multi-agent systems

| Paper | Year | Contribution | Links |
|---|---|---|---|
| CAMEL | 2023 | Role-playing framework in which two agents cooperate through "inception prompting" | [arXiv:2303.17760](https://arxiv.org/abs/2303.17760) |
| ChatDev | 2023 | Virtual software company of role-specialised agents that communicate through a chat chain | [arXiv:2307.07924](https://arxiv.org/abs/2307.07924) |
| MetaGPT | 2023 | Encodes standard operating procedures into multi-agent collaboration for software engineering | [arXiv:2308.00352](https://arxiv.org/abs/2308.00352) |
| AutoGen | 2023 | Microsoft framework for building applications from conversing, customisable agents | [arXiv:2308.08155](https://arxiv.org/abs/2308.08155) |
| Magentic-One | 2024 | Generalist multi-agent system with an orchestrator directing web, file, coding and terminal agents | [arXiv:2411.04468](https://arxiv.org/abs/2411.04468) |
| Why Do Multi-Agent LLM Systems Fail? | 2025 | Empirical taxonomy of failure modes in multi-agent systems (MAST), grouped into specification, inter-agent and verification failures | [arXiv:2503.13657](https://arxiv.org/abs/2503.13657) |

### Software-engineering agents

| Paper | Year | Contribution | Links |
|---|---|---|---|
| SWE-bench | 2023 | Benchmark of real GitHub issues that became the standard measure of coding agents | [arXiv:2310.06770](https://arxiv.org/abs/2310.06770) |
| SWE-agent | 2024 | Introduced the agent-computer interface (ACI): tools and feedback designed for models rather than humans | [arXiv:2405.15793](https://arxiv.org/abs/2405.15793) |
| Agentless | 2024 | Showed a fixed localise-repair-validate pipeline could match more complex agents on SWE-bench | [arXiv:2407.01489](https://arxiv.org/abs/2407.01489) |
| OpenHands | 2024 | Open platform for software-development agents (formerly OpenDevin) | [arXiv:2407.16741](https://arxiv.org/abs/2407.16741) |
| SWE-smith | 2025 | Pipeline for generating large volumes of software-engineering training tasks for agents | [arXiv:2504.21798](https://arxiv.org/abs/2504.21798) |

### Training agents with reinforcement learning

| Paper | Year | Contribution | Links |
|---|---|---|---|
| DeepSeek-R1 | 2025 | Showed reinforcement learning with verifiable rewards can elicit long reasoning; widely reproduced in agent training | [arXiv:2501.12948](https://arxiv.org/abs/2501.12948) |
| Search-R1 | 2025 | Trains models with RL to interleave reasoning with search-engine calls | [arXiv:2503.09516](https://arxiv.org/abs/2503.09516) |
| Kimi K2: Open Agentic Intelligence | 2025 | Open-weight model report detailing large-scale synthetic tool-use data and agentic RL | [arXiv:2507.20534](https://arxiv.org/abs/2507.20534) |
| GEPA | 2025 | Reflective, evolutionary prompt optimisation that can outperform RL fine-tuning for compound AI systems | [arXiv:2507.19457](https://arxiv.org/abs/2507.19457) |
| Agent Lightning | 2025 | Decouples agent execution from training so existing agents can be optimised with RL | [arXiv:2508.03680](https://arxiv.org/abs/2508.03680) |
| GLM-5: From Vibe Coding to Agentic Engineering | 2026 | Open-weight model report describing asynchronous agentic RL infrastructure for long-horizon coding and agent tasks | [arXiv:2602.15763](https://arxiv.org/abs/2602.15763) |
| Kimi K2.5: Visual Agentic Intelligence | 2026 | Multimodal agentic model report introducing Agent Swarm, self-directed parallel orchestration of sub-agents | [arXiv:2602.02276](https://arxiv.org/abs/2602.02276) |

### Security and safety

| Paper | Year | Contribution | Links |
|---|---|---|---|
| AgentDojo | 2024 | Dynamic environment for evaluating prompt-injection attacks and defences on tool-using agents | [arXiv:2406.13352](https://arxiv.org/abs/2406.13352) |
| Defeating Prompt Injections by Design (CaMeL) | 2025 | Separates control flow from untrusted data with capabilities, giving security guarantees by construction | [arXiv:2503.18813](https://arxiv.org/abs/2503.18813) |
| Model Context Protocol: Landscape, Security Threats, and Future Research Directions | 2025 | Survey of the MCP lifecycle and its attack surface | [arXiv:2503.23278](https://arxiv.org/abs/2503.23278) |
| Design Patterns for Securing LLM Agents against Prompt Injections | 2025 | Catalogue of architectural patterns (plan-then-execute, dual LLM and others) that bound injection risk | [arXiv:2506.08837](https://arxiv.org/abs/2506.08837) |

### Evaluation and measurement

| Paper | Year | Contribution | Links |
|---|---|---|---|
| WebArena | 2023 | Self-hosted realistic websites for evaluating autonomous web agents | [arXiv:2307.13854](https://arxiv.org/abs/2307.13854) |
| AgentBench | 2023 | First broad multi-environment benchmark of LLMs acting as agents | [arXiv:2308.03688](https://arxiv.org/abs/2308.03688) |
| GAIA | 2023 | Questions simple for humans but requiring multi-step tool use and browsing for AI assistants | [arXiv:2311.12983](https://arxiv.org/abs/2311.12983) |
| OSWorld | 2024 | Real computer environments for evaluating multimodal computer-use agents | [arXiv:2404.07972](https://arxiv.org/abs/2404.07972) |
| τ-bench | 2024 | Tool-agent-user interaction benchmark in retail and airline domains with policy constraints | [arXiv:2406.12045](https://arxiv.org/abs/2406.12045) |
| Measuring AI Ability to Complete Long Tasks | 2025 | METR's "time horizon" metric: the length of human task an agent can complete at 50% reliability, and its growth over time | [arXiv:2503.14499](https://arxiv.org/abs/2503.14499) |
| τ²-bench | 2025 | Extends τ-bench to dual-control settings where both agent and user act on a shared environment | [arXiv:2506.07982](https://arxiv.org/abs/2506.07982) |
| SWE-Bench Pro | 2025 | Harder, long-horizon software-engineering tasks, including held-out commercial codebases | [arXiv:2509.16941](https://arxiv.org/abs/2509.16941) |
| GDPval | 2025 | OpenAI evaluation of model performance on real work products across occupations | [arXiv:2510.04374](https://arxiv.org/abs/2510.04374) |
| Terminal-Bench | 2026 | Hard, realistic command-line tasks with verified tests; Terminal-Bench 2.0 is widely reported for coding agents | [arXiv:2601.11868](https://arxiv.org/abs/2601.11868) |
| SkillsBench | 2026 | Measures how much packaged agent skills (instructions plus resources) help across diverse tasks | [arXiv:2602.12670](https://arxiv.org/abs/2602.12670) |

### Surveys

| Paper | Year | Contribution | Links |
|---|---|---|---|
| A Survey on Large Language Model based Autonomous Agents | 2023 | Widely cited survey organising agents by construction, application and evaluation | [arXiv:2308.11432](https://arxiv.org/abs/2308.11432) |
| The Rise and Potential of Large Language Model Based Agents | 2023 | 86-page survey covering brain/perception/action framing, multi-agent societies and open problems | [arXiv:2309.07864](https://arxiv.org/abs/2309.07864) |
| A Survey of Context Engineering for Large Language Models | 2025 | Systematises context retrieval, processing and management for LLMs and agents | [arXiv:2507.13334](https://arxiv.org/abs/2507.13334) |
| The Landscape of Agentic Reinforcement Learning for LLMs | 2025 | Survey of RL for agentic LLMs, with environments, benchmarks and frameworks; published in TMLR | [arXiv:2509.02547](https://arxiv.org/abs/2509.02547) |
| Memory in the Age of AI Agents | 2025 | Survey of agent memory forms, functions and dynamics | [arXiv:2512.13564](https://arxiv.org/abs/2512.13564) |
| A Survey of Agentic Reasoning for Large Language Models | 2026 | Organises the field into foundational, self-evolving and collective (multi-agent) reasoning | [arXiv:2601.12538](https://arxiv.org/abs/2601.12538) |
| The Evolution of Tool Use in LLM Agents | 2026 | Survey tracing tool use from single calls to multi-tool orchestration | [arXiv:2603.22862](https://arxiv.org/abs/2603.22862) |

For continuously updated paper lists, see [Lists](Lists#research-papers).

## Essential guides and essays

### Vendor engineering guides

| Name | Description | Links |
|---|---|---|
| Building Effective Agents (Anthropic, 2024) | Distinguishes workflows from agents and describes prompt chaining, routing, parallelisation, orchestrator-workers and evaluator-optimiser patterns | [anthropic.com](https://www.anthropic.com/engineering/building-effective-agents) |
| A Practical Guide to Building Agents (OpenAI, 2025) | Covers model selection, tool design, instructions, single- versus multi-agent orchestration and guardrails | [PDF](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) |
| Effective context engineering for AI agents (Anthropic, 2025) | Treats context as a finite resource; covers compaction, structured note-taking and sub-agent architectures | [anthropic.com](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) |
| How we built our multi-agent research system (Anthropic, 2025) | Design, prompting, evaluation and production lessons from an orchestrator-worker research agent | [anthropic.com](https://www.anthropic.com/engineering/multi-agent-research-system) |
| Writing effective tools for agents (Anthropic, 2025) | How to design, evaluate and iterate on tools for LLM agents | [anthropic.com](https://www.anthropic.com/engineering/writing-tools-for-agents) |
| Equipping agents for the real world with Agent Skills (Anthropic, 2025) | Introduces skills: folders of instructions, scripts and resources loaded on demand through progressive disclosure | [anthropic.com](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills) |
| Code execution with MCP (Anthropic, 2025) | Presenting MCP servers as code APIs so agents load tools on demand and filter data before it reaches the context | [anthropic.com](https://www.anthropic.com/engineering/code-execution-with-mcp) |
| Effective harnesses for long-running agents (Anthropic, 2025) | Patterns for agents that work across many context windows: initialiser agents, progress files and incremental work | [anthropic.com](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) |
| Demystifying evals for AI agents (Anthropic) | Practical guide to designing evaluations and graders for agents | [anthropic.com](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) |
| Claude Code best practices (Anthropic) | Workflows for agentic coding: context files, planning, test-driven loops and parallel sessions | [anthropic.com](https://www.anthropic.com/engineering/claude-code-best-practices) |
| Agents whitepaper (Google, 2024) | Google's introduction to agent architecture: model, tools, orchestration layer, extensions and data stores | [kaggle.com](https://www.kaggle.com/whitepaper-agents) |
| Anthropic engineering blog | Index of all of the above and later posts | [anthropic.com/engineering](https://www.anthropic.com/engineering) |

### Independent essays

| Name | Description | Links |
|---|---|---|
| LLM Powered Autonomous Agents (Lilian Weng, 2023) | The standard overview of agent components (planning, memory, tool use) and the research behind each | [lilianweng.github.io](https://lilianweng.github.io/posts/2023-06-23-agent/) |
| Agents (Chip Huyen, 2025) | Chapter-length essay on agent definitions, tools, planning, failure modes and evaluation, adapted from *AI Engineering* | [huyenchip.com](https://huyenchip.com/2025/01/07/agents.html) |
| 12-Factor Agents (HumanLayer) | Twelve principles for production LLM software, such as owning prompts, owning the control flow and keeping agents small | [GitHub](https://github.com/humanlayer/12-factor-agents) |
| Don't Build Multi-Agents (Cognition, 2025) | Argues that sharing full context and avoiding conflicting implicit decisions matter more than splitting work across agents | [cognition.ai](https://cognition.ai/blog/dont-build-multi-agents) |
| Context Engineering for AI Agents: Lessons from Building Manus (2025) | Production lessons on KV-cache hit rates, masking tools rather than removing them, and using the file system as memory | [manus.im](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus) |
| How to Build an Agent (Thorsten Ball, Amp, 2025) | Builds a working code-editing agent in a few hundred lines to show that the core loop is simple | [ampcode.com](https://ampcode.com/how-to-build-an-agent) |
| Context Engineering for Agents (Lance Martin, 2025) | Frames context strategies as write, select, compress and isolate | [blog](https://rlancemartin.github.io/2025/06/23/context_engineering/) |
| How Long Contexts Fail (Drew Breunig, 2025) | Names failure modes such as context poisoning, distraction, confusion and clash | [dbreunig.com](https://www.dbreunig.com/2025/06/22/how-contexts-fail-and-how-to-fix-them.html) |
| Context Rot (Chroma, 2025) | Measures how model performance degrades as input length grows, even on simple tasks | [research.trychroma.com](https://research.trychroma.com/context-rot) |
| The lethal trifecta (Simon Willison, 2025) | Private data, untrusted content and external communication together make an agent exploitable by prompt injection | [simonwillison.net](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) |
| Defining "agent" (Simon Willison, 2025) | Argues for "an LLM agent runs tools in a loop to achieve a goal" as a working definition | [simonwillison.net](https://simonwillison.net/2025/Sep/18/agents/) |
| Simon Willison on AI agents | Ongoing, well-sourced notes on agents, tools, prompt injection and coding agents | [simonwillison.net/tags/ai-agents](https://simonwillison.net/tags/ai-agents/) |
| Agent Engineering (Latent Space) | Swyx's framing of agent engineering as a discipline, with a working definition of agents | [latent.space](https://www.latent.space/p/agent) |
| What We Learned from a Year of Building with LLMs | Practitioner lessons on prompting, RAG, evals and operations from six authors | [applied-llms.org](https://applied-llms.org/) |
| Your AI Product Needs Evals (Hamel Husain) | The case for systematic, domain-specific evaluation and error analysis | [hamel.dev](https://hamel.dev/blog/posts/evals/) |
| Software Is Changing (Again) (Andrej Karpathy, 2025) | Talk on "Software 3.0", partial-autonomy products and building for agents | [YouTube](https://www.youtube.com/watch?v=LCEmiRjPEtQ) |
| The Bitter Lesson (Rich Sutton, 2019) | Short essay arguing that general methods which scale with computation win in the long run; often cited in agent-design debates | [incompleteideas.net](http://www.incompleteideas.net/IncIdeas/BitterLesson.html) |

### Prompting references

| Name | Description | Links |
|---|---|---|
| Claude prompt engineering guide | Anthropic's official prompting documentation, including agentic and tool-use guidance | [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) |
| Gemini prompting strategies | Google's official prompting guide | [ai.google.dev](https://ai.google.dev/gemini-api/docs/prompting-strategies) |
| Prompt Engineering Guide (DAIR.AI) | Open guide to prompting techniques, including agent and RAG sections | [promptingguide.ai](https://www.promptingguide.ai/) |

## Free courses

| Name | Description | Links |
|---|---|---|
| Hugging Face AI Agents Course | Free certified course covering agent fundamentals and frameworks such as smolagents, LlamaIndex and LangGraph | [huggingface.co](https://huggingface.co/learn/agents-course), [GitHub](https://github.com/huggingface/agents-course) |
| Hugging Face MCP Course | Free course on building MCP servers and clients | [huggingface.co](https://huggingface.co/learn/mcp-course) |
| Microsoft AI Agents for Beginners | 18 lessons with code samples on agent design patterns, tool use, RAG, planning, multi-agent systems and production | [GitHub](https://github.com/microsoft/ai-agents-for-beginners) |
| Microsoft MCP for Beginners | Cross-language curriculum on the Model Context Protocol | [GitHub](https://github.com/microsoft/mcp-for-beginners) |
| Google / Kaggle 5-Day AI Agents Intensive | Self-paced materials from Google's agents intensive: whitepapers, codelabs and livestream recordings | [kaggle.com](https://www.kaggle.com/learn-guide/5-day-agents) |
| Berkeley CS294/194-196: LLM Agents (Fall 2024) | MOOC lectures by researchers from OpenAI, Google DeepMind, Meta and others on reasoning, tools and agent applications | [llmagents-learning.org](https://llmagents-learning.org/f24) |
| Berkeley Advanced LLM Agents (Spring 2025) | Follow-on MOOC on reasoning, planning, coding agents, formal mathematics and safety | [llmagents-learning.org](https://llmagents-learning.org/sp25) |
| Berkeley Agentic AI (Fall 2025) | Third course in the series, on agentic AI systems and their infrastructure | [rdi.berkeley.edu](https://rdi.berkeley.edu/agentic-ai/f25) |
| Stanford CS329A: Self-Improving AI Agents | Graduate seminar with public reading list and slides on self-improvement, RL and test-time compute | [cs329a.stanford.edu](https://cs329a.stanford.edu/) |
| DeepLearning.AI: Agentic AI | Andrew Ng's course on the reflection, tool-use, planning and multi-agent design patterns | [deeplearning.ai](https://www.deeplearning.ai/courses/agentic-ai/) |
| DeepLearning.AI short courses | One- to two-hour courses, many on agents, e.g. [AI Agents in LangGraph](https://www.deeplearning.ai/short-courses/ai-agents-in-langgraph/), [Multi AI Agent Systems with crewAI](https://www.deeplearning.ai/short-courses/multi-ai-agent-systems-with-crewai/), [MCP with Anthropic](https://www.deeplearning.ai/short-courses/mcp-build-rich-context-ai-apps-with-anthropic/), [Claude Code](https://www.deeplearning.ai/short-courses/claude-code-a-highly-agentic-coding-assistant/) and [Evaluating AI Agents](https://www.deeplearning.ai/short-courses/evaluating-ai-agents/) | [deeplearning.ai](https://www.deeplearning.ai/short-courses/) |
| Anthropic Academy | Free courses on the Claude API, MCP and Claude Code | [anthropic.skilljar.com](https://anthropic.skilljar.com/) |
| GenAI Agents (Nir Diamant) | Notebook tutorials implementing dozens of agent techniques, from simple bots to multi-agent systems | [GitHub](https://github.com/NirDiamant/GenAI_Agents) |
| Agents Towards Production (Nir Diamant) | Code-first tutorials on deployment concerns: memory, observability, security, evaluation and orchestration | [GitHub](https://github.com/NirDiamant/agents-towards-production) |
| Claude Cookbooks | Anthropic's notebooks for tool use, agents, RAG and the Agent SDK | [GitHub](https://github.com/anthropics/claude-cookbooks) |
| OpenAI Cookbook | OpenAI's examples, including the Agents SDK, function calling and evaluations | [GitHub](https://github.com/openai/openai-cookbook) |
| Hugging Face LLM Course | Background on transformers, fine-tuning and reasoning models | [huggingface.co](https://huggingface.co/learn/llm-course) |

Note: Anthropic's older [anthropics/courses](https://github.com/anthropics/courses) repository is ⚠️ archived; its material is superseded by Anthropic Academy and the Claude Cookbooks.

## Books

| Name | Description | Links |
|---|---|---|
| *AI Engineering* (Chip Huyen, O'Reilly, 2025) | Building applications on foundation models: evaluation, prompting, RAG, agents, fine-tuning and inference optimisation | [O'Reilly](https://www.oreilly.com/library/view/ai-engineering/9781098166298/) |
| *Building Applications with AI Agents* (Michael Albada, O'Reilly, 2025) | Design and implementation of single- and multi-agent systems, with trade-offs | [O'Reilly](https://www.oreilly.com/library/view/building-applications-with/9781098176495/) |
| *Agentic Design Patterns* (Antonio Gullí, Springer, 2025) | Hands-on catalogue of 21 agent patterns with LangChain, LangGraph, CrewAI and Google ADK examples | [Springer](https://link.springer.com/book/10.1007/978-3-032-01402-3) |
| *Designing Multi-Agent Systems* (Victor Dibia) | Principles and patterns for multi-agent systems by a contributor to AutoGen | [multiagentbook.com](https://multiagentbook.com/) |
| *Build an AI Agent (From Scratch)* (Jungjun Hur and Younghee Song, Manning) | Builds an agent's components step by step without a framework | [Manning](https://www.manning.com/books/build-an-ai-agent-from-scratch) |
| *AI Agents in Action* (Micheal Lanham, Manning) | Practical guide to building agents and multi-agent systems with current frameworks | [Manning](https://www.manning.com/books/ai-agents-in-action) |
| *Build a Large Language Model (From Scratch)* (Sebastian Raschka, Manning, 2024) | Implements a GPT-style model end to end; useful grounding in what sits beneath an agent | [Manning](https://www.manning.com/books/build-a-large-language-model-from-scratch) |
| *Hands-On Large Language Models* (Jay Alammar and Maarten Grootendorst, O'Reilly, 2024) | Illustrated introduction to LLM internals and applications | [O'Reilly](https://www.oreilly.com/library/view/hands-on-large-language/9781098150952/) |
| *Prompt Engineering for LLMs* (John Berryman and Albert Ziegler, O'Reilly, 2024) | Prompt design from the authors' work on GitHub Copilot, including agentic workflows | [O'Reilly](https://www.oreilly.com/library/view/prompt-engineering-for/9781098153427/) |
| *Multi-Agent Reinforcement Learning: Foundations and Modern Approaches* (Albrecht, Christianos and Schäfer, MIT Press, 2024) | Textbook on MARL; free PDF from the authors | [marl-book.com](https://www.marl-book.com/) |
| *Artificial Intelligence: A Modern Approach* (Russell and Norvig, 4th ed.) | The classic textbook; its rational-agent framing predates and informs LLM agents | [aima.cs.berkeley.edu](https://aima.cs.berkeley.edu/) |
| *Selling to Agents: The Merchant Playbook for Agentic Commerce* (Francesco Marinoni Moretto, Affero Press, 2026) | What merchants need to publish so that agents can discover, understand and buy from them, and how the commerce protocols fit together | [Site](https://sellingtoagents.com) |

## Newsletters, podcasts and communities

### Newsletters and blogs

| Name | Description | Links |
|---|---|---|
| Simon Willison's Weblog | Near-daily, carefully sourced notes on LLMs, tools, agents and prompt injection | [simonwillison.net](https://simonwillison.net/) |
| Latent Space | Newsletter and podcast for AI engineers, with frequent agent coverage | [latent.space](https://www.latent.space/) |
| AINews (smol.ai) | Daily automated digest of AI discussion across X, Reddit and Discord | [news.smol.ai](https://news.smol.ai/) |
| Import AI (Jack Clark) | Weekly research-focused newsletter with policy context | [jack-clark.net](https://jack-clark.net/) |
| The Batch (DeepLearning.AI) | Weekly news and commentary from Andrew Ng's team | [deeplearning.ai](https://www.deeplearning.ai/the-batch/) |
| Interconnects (Nathan Lambert) | Analysis of post-training, RL, open models and reasoning | [interconnects.ai](https://www.interconnects.ai/) |
| Ahead of AI (Sebastian Raschka) | Research summaries and paper lists on LLM training and architecture | [magazine.sebastianraschka.com](https://magazine.sebastianraschka.com/) |
| One Useful Thing (Ethan Mollick) | Essays on practical use of AI in work and education | [oneusefulthing.org](https://www.oneusefulthing.org/) |
| TLDR AI | Daily short summaries of AI news | [tldr.tech/ai](https://tldr.tech/ai) |
| Ben's Bites | Daily newsletter on AI products and tools | [bensbites.com](https://bensbites.com/) |

### Podcasts and video

| Name | Description | Links |
|---|---|---|
| Latent Space podcast | Interviews with builders of agents, models and developer tools | [latent.space/podcast](https://www.latent.space/podcast) |
| Dwarkesh Podcast | Long-form interviews with AI researchers and lab leaders | [dwarkesh.com](https://www.dwarkesh.com/podcast) |
| The Cognitive Revolution | Interviews on AI capabilities, applications and safety | [cognitiverevolution.ai](https://www.cognitiverevolution.ai/) |
| No Priors | Interviews with AI founders and researchers | [nopriors.com](https://www.nopriors.com/) |
| TWIML AI Podcast | Long-running machine-learning interview show | [twimlai.com](https://twimlai.com/) |
| Practical AI | Accessible, applied discussions of AI in production | [practicalai.fm](https://practicalai.fm/) |
| AI Engineer (YouTube) | Recorded talks from the AI Engineer conferences, with many agent tracks | [YouTube](https://www.youtube.com/@aiDotEngineer), [ai.engineer](https://www.ai.engineer/) |
| Andrej Karpathy (YouTube) | Lectures on how LLMs work, from tokenisers to building GPT | [YouTube](https://www.youtube.com/@AndrejKarpathy) |

### Communities

| Name | Description | Links |
|---|---|---|
| Hugging Face | Hub, Discord server and daily curated papers page | [Papers](https://huggingface.co/papers), [Discord](https://discord.com/invite/huggingface) |
| alphaXiv | Discussion layer and summaries on top of arXiv papers | [alphaxiv.org](https://www.alphaxiv.org/) |
| Model Context Protocol community | Official discussion channels and working groups for MCP | [modelcontextprotocol.io](https://modelcontextprotocol.io/community/communication), [GitHub](https://github.com/modelcontextprotocol) |
| Agentic AI Foundation (AAIF) | Linux Foundation body stewarding open agent standards | [aaif.io](https://aaif.io/) |
| r/LocalLLaMA | Large community for open-weight models and local agents | [reddit.com](https://www.reddit.com/r/LocalLLaMA/) |
| r/AI_Agents | Discussion of agent building and tooling | [reddit.com](https://www.reddit.com/r/AI_Agents/) |
| Hacker News | Frequent, often critical, discussion of agent releases and essays | [news.ycombinator.com](https://news.ycombinator.com/) |

**See also:** [Agent](Agent) · [Frameworks](Frameworks) · [Protocols](Protocols) · [Agent Applications](Applications) · [Evaluation](Evaluation) · [Glossary](Glossary) · [Lists](Lists)

*Last reviewed: October 2026*

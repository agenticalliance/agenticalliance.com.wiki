# Agent Frameworks

Agent frameworks are libraries, SDKs and runtimes that supply the scaffolding around a language model so that it can act as an [Agent](Agent): the tool-calling loop, state and memory, multi-step workflows, coordination between agents, human approval, and deployment. This page maps the landscape as of October 2026, grouped by approach and ordered roughly from most to least widely used within each section. Many frameworks speak the same interoperability [Protocols](Protocols) (MCP for tools, A2A for agent-to-agent), so the categories overlap. Coding agents built *on* these frameworks are listed on [Agent Applications](Applications); tracing and evaluation tools are on [Evaluation](Evaluation). Inclusion is not an endorsement.

**Contents:** [Vendor SDKs](#vendor-sdks) · [Managed agent runtimes](#managed-agent-runtimes) · [Orchestration & multi-agent](#orchestration--multi-agent) · [Lightweight & code-centric](#lightweight--code-centric) · [TypeScript & JavaScript](#typescript--javascript) · [Other languages](#other-languages) · [Low-code & visual builders](#low-code--visual-builders) · [Memory](#memory) · [RAG & data](#rag--data) · [Structured output & optimisation](#structured-output--optimisation) · [Durable execution](#durable-execution) · [Browser & computer use](#browser--computer-use) · [Voice & real-time](#voice--real-time) · [Status notes / deprecations](#status-notes--deprecations) · [Choosing a framework](#choosing-a-framework)

## Vendor SDKs

First-party open-source toolkits from model providers and cloud platforms. Most are usable with other vendors' models, though each is best integrated with its own platform.

| Framework | Description | Language | Licence | Links |
|---|---|---|---|---|
| **OpenAI Agents SDK** | Successor to Swarm: agents, handoffs, guardrails, sessions and tracing; since April 2026 also a model-native harness with sandboxed execution (shell, file patching, pluggable sandbox providers) | Python, TypeScript | MIT | [Docs](https://openai.github.io/openai-agents-python/) · [Python](https://github.com/openai/openai-agents-python) · [JS](https://github.com/openai/openai-agents-js) |
| **Claude Agent SDK** | The harness behind Claude Code (formerly "Claude Code SDK") as a library: built-in file, shell and web tools, sub-agents, skills, hooks, permissions and MCP | Python, TypeScript | MIT (Python); Anthropic Commercial Terms (TypeScript) | [Docs](https://code.claude.com/docs/en/agent-sdk/overview) · [Python](https://github.com/anthropics/claude-agent-sdk-python) · [TS](https://github.com/anthropics/claude-agent-sdk-typescript) |
| **Google Agent Development Kit (ADK)** | Code-first toolkit for building, evaluating and deploying agents; version 2.0 (2026) added a graph-based workflow runtime alongside LLM-driven delegation, plus native A2A support | Python, TypeScript, Go, Java | Apache-2.0 | [Docs](https://google.github.io/adk-docs/) · [Python](https://github.com/google/adk-python) · [JS](https://github.com/google/adk-js) · [Go](https://github.com/google/adk-go) · [Java](https://github.com/google/adk-java) |
| **Microsoft Agent Framework** | Unified successor to AutoGen and Semantic Kernel (1.0 GA April 2026): agents, graph-based workflows, multi-agent orchestration patterns, MCP and A2A, with hosting on Foundry Agent Service | Python, .NET | MIT | [Docs](https://learn.microsoft.com/en-us/agent-framework/) · [Repo](https://github.com/microsoft/agent-framework) |
| **Strands Agents** | AWS's model-driven agent SDK; since September 2026 a Python/TypeScript monorepo that also ships "Strands Harness", a batteries-included agent (shell, file, web tools, memory, sub-agents, skills) | Python, TypeScript | Apache-2.0 | [Site](https://strandsagents.com) · [Repo](https://github.com/strands-agents/harness-sdk) |
| **Genkit** | Google/Firebase framework for AI features and agents: flows, tool calling, RAG, local developer UI | TypeScript, Go, Python | Apache-2.0 | [Site](https://genkit.dev) · [Repo](https://github.com/genkit-ai/genkit) |
| **NVIDIA NeMo Agent Toolkit** | Framework-agnostic library for composing, profiling and optimising agent workflows built with LangChain, CrewAI, LlamaIndex and others | Python | Apache-2.0 | [Docs](https://docs.nvidia.com/nemo/agent-toolkit/latest/) · [Repo](https://github.com/NVIDIA/NeMo-Agent-Toolkit) |
| **BeeAI Framework** | IBM-originated framework (Linux Foundation) for production multi-agent systems, with A2A and MCP integrations | Python, TypeScript | Apache-2.0 | [Docs](https://framework.beeai.dev) · [Repo](https://github.com/i-am-bee/beeai-framework) |
| **OGX** (formerly Llama Stack) | Self-hostable, OpenAI-compatible API server with Responses API, tool calling, MCP and vector stores, for building agents on any model | Python | MIT | [Docs](https://ogx-ai.github.io/) · [Repo](https://github.com/ogx-ai/ogx) |

## Managed agent runtimes

Hosted services that run agents (sessions, sandboxes, memory, identity, scaling) so teams need not operate that infrastructure. Generally proprietary and usage-billed; several accept agents written with any framework.

| Framework | Description | Language | Licence | Links |
|---|---|---|---|---|
| **Amazon Bedrock AgentCore** | Framework- and model-agnostic AWS services for deploying agents: runtime, memory, gateway (tools/MCP), identity, code interpreter, browser and observability | Any (SDKs: Python, TypeScript) | Proprietary service; SDKs Apache-2.0 | [Site](https://aws.amazon.com/bedrock/agentcore/) · [SDK](https://github.com/aws/bedrock-agentcore-sdk-python) · [CLI](https://github.com/aws/agentcore-cli) |
| **Claude Managed Agents** | Anthropic-hosted agent harness (public beta April 2026): agents, environments and sessions run in a managed sandbox with tools, MCP and skills | Any (REST; Anthropic SDKs) | Proprietary service | [Docs](https://platform.claude.com/docs/en/managed-agents/overview) |
| **Microsoft Foundry Agent Service** | Azure service for hosting and operating agents, including containerised Agent Framework agents ("hosted agents") | Any (Python, .NET SDKs) | Proprietary service | [Docs](https://learn.microsoft.com/en-us/azure/foundry/agents/overview) |
| **Gemini Enterprise Agent Platform** | Google Cloud's agent platform (renamed from Vertex AI in April 2026), including its managed Agent Runtime and Memory Bank for ADK and other frameworks | Any | Proprietary service | [Docs](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime) |
| **LangSmith Deployment** (formerly LangGraph Platform) | Managed or self-hosted runtime for long-running, stateful agents with task queues, persistence and streaming | Python, TypeScript | Proprietary service | [Docs](https://docs.langchain.com/langsmith/deployment) |

## Orchestration & multi-agent

General-purpose frameworks for stateful workflows and for systems of several cooperating agents.

| Framework | Description | Language | Licence | Links |
|---|---|---|---|---|
| **LangGraph** | Low-level, graph-based orchestration with checkpointed state, durable execution, streaming and human-in-the-loop; the runtime under LangChain agents | Python, TypeScript | MIT | [Docs](https://docs.langchain.com/oss/python/langgraph/) · [Repo](https://github.com/langchain-ai/langgraph) |
| **LangChain** | Model and tool integrations plus a high-level `create_agent` loop with middleware (v1, October 2025), built on LangGraph | Python, TypeScript | MIT | [Docs](https://docs.langchain.com/oss/python/langchain/overview) · [Repo](https://github.com/langchain-ai/langchain) |
| **Deep Agents** | LangChain's harness for long-horizon agents: planning tool, virtual filesystem, sub-agents and detailed system prompts | Python, TypeScript | MIT | [Docs](https://docs.langchain.com/oss/python/deepagents/overview) · [Python](https://github.com/langchain-ai/deepagents) · [JS](https://github.com/langchain-ai/deepagentsjs) |
| **CrewAI** | Role-based agents collaborating as "crews", plus event-driven "flows" for deterministic control; independent of LangChain | Python | MIT | [Docs](https://docs.crewai.com) · [Repo](https://github.com/crewAIInc/crewAI) |
| **AG2** | Community fork and continuation of AutoGen 0.2 (conversable agents, group chat), maintained by original AutoGen creators | Python | Apache-2.0 | [Site](https://ag2.ai) · [Repo](https://github.com/ag2ai/ag2) |
| **Agno** (formerly Phidata) | Framework plus "AgentOS" runtime and web UI for building and running agents, teams and workflows as a service | Python | Apache-2.0 | [Docs](https://docs.agno.com) · [Repo](https://github.com/agno-agi/agno) |
| **AgentScope** | Alibaba-originated framework for distributed, long-running multi-agent applications with visual debugging | Python, Java | Apache-2.0 | [Docs](https://docs.agentscope.io/) · [Python](https://github.com/agentscope-ai/agentscope) · [Java](https://github.com/agentscope-ai/agentscope-java) |
| **CAMEL** | Research-oriented multi-agent framework (role-playing agents, societies, data generation); also home of the OWL task-automation agent | Python | Apache-2.0 | [Docs](https://docs.camel-ai.org/) · [Repo](https://github.com/camel-ai/camel) · [OWL](https://github.com/camel-ai/owl) |
| **MetaGPT** | Multi-agent framework that assigns software-company roles (product manager, architect, engineer) using SOPs; development has slowed as the team focuses on its commercial product | Python | MIT | [Repo](https://github.com/FoundationAgents/MetaGPT) |
| **ChatDev** | Originally a virtual software company of agents; version 2.0 ("DevAll") is a zero-code multi-agent orchestration platform | Python | Apache-2.0 | [Repo](https://github.com/OpenBMB/ChatDev) |
| **Swarms** | Enterprise-oriented multi-agent orchestration with many prebuilt topologies (sequential, hierarchical, mixture-of-agents) | Python | Apache-2.0 | [Docs](https://docs.swarms.world) · [Repo](https://github.com/kyegomez/swarms) |
| **Agency Swarm** | Multi-agent "agency" framework with defined communication flows, built on the OpenAI Agents SDK | Python | MIT | [Docs](https://agency-swarm.ai/) · [Repo](https://github.com/VRSEN/agency-swarm) |
| **Langroid** | Multi-agent programming framework built around message-passing agents and tasks, from CMU/UW-Madison researchers | Python | MIT | [Docs](https://langroid.github.io/langroid/) · [Repo](https://github.com/langroid/langroid) |
| **Griptape** | Modular framework of agents, pipelines and workflows with off-prompt data handling | Python | Apache-2.0 | [Site](https://www.griptape.ai) · [Repo](https://github.com/griptape-ai/griptape) |
| **Apache Burr** | State-machine framework for decision-making applications, with persistence and a tracking UI (Apache incubating) | Python | Apache-2.0 | [Site](https://burr.apache.org/) · [Repo](https://github.com/apache/burr) |
| **Agent Squad** (formerly Multi-Agent Orchestrator) | Intent-classifying router that dispatches conversations among specialised agents; originated at AWS Labs | Python, TypeScript | Apache-2.0 | [Docs](https://2fastlabs.github.io/agent-squad/) · [Repo](https://github.com/2FastLabs/agent-squad) |
| **PraisonAI** | Low-code multi-agent framework with self-reflection, YAML configuration and many integrations | Python | MIT | [Docs](https://praison.ai/docs) · [Repo](https://github.com/MervinPraison/PraisonAI) |
| **Qwen-Agent** | Agent framework from the Qwen team with function calling, code interpreter and RAG, used to build Qwen Chat | Python | Apache-2.0 | [Repo](https://github.com/QwenLM/Qwen-Agent) |
| **any-agent** | Mozilla.ai's single interface for running and evaluating agents across multiple frameworks | Python | Apache-2.0 | [Docs](https://docs.mozilla.ai/any-agent) · [Repo](https://github.com/mozilla-ai/any-agent) |
| **mcp-agent** | Builds agents from MCP servers using the workflow patterns in Anthropic's "Building effective agents" | Python | Apache-2.0 | [Repo](https://github.com/lastmile-ai/mcp-agent) |

## Lightweight & code-centric

Small libraries that keep the agent loop explicit and close to plain code.

| Framework | Description | Language | Licence | Links |
|---|---|---|---|---|
| **Pydantic AI** | Type-safe agent framework from the Pydantic team: typed dependencies and outputs, graph support, durable execution integrations | Python | MIT | [Docs](https://pydantic.dev/docs/ai/overview/) · [Repo](https://github.com/pydantic/pydantic-ai) |
| **smolagents** | Hugging Face's minimal library for agents that write their actions as Python code (CodeAct), with sandboxed execution options | Python | Apache-2.0 | [Docs](https://huggingface.co/docs/smolagents) · [Repo](https://github.com/huggingface/smolagents) |
| **Atomic Agents** | Composes agents from small, schema-defined input/output components built on Instructor and Pydantic | Python | MIT | [Docs](https://eigenwise.github.io/atomic-agents/) · [Repo](https://github.com/Eigenwise/atomic-agents) |
| **Mirascope** | "Anti-framework" of thin, typed primitives for LLM calls, tools and agents | Python | MIT | [Site](https://mirascope.com) · [Repo](https://github.com/Mirascope/mirascope) |
| **Marvin** | Prefect's library for typed AI functions, tasks and threads; absorbed the archived ControlFlow project | Python | Apache-2.0 | [Docs](https://marvin.mintlify.app) · [Repo](https://github.com/PrefectHQ/marvin) |

## TypeScript & JavaScript

Frameworks native to the JavaScript ecosystem. Several vendor SDKs above also have TypeScript editions (OpenAI Agents JS, Claude Agent SDK, ADK TypeScript, Strands TypeScript, Genkit).

| Framework | Description | Language | Licence | Links |
|---|---|---|---|---|
| **AI SDK** (Vercel) | Provider-agnostic toolkit for model calls, tool use, structured output, agent loops and streaming UI hooks for React, Svelte and Vue | TypeScript | Apache-2.0 | [Docs](https://ai-sdk.dev) · [Repo](https://github.com/vercel/ai) |
| **Mastra** | Full-stack TypeScript framework with agents, graph workflows, memory, RAG, evals and a local playground | TypeScript | Apache-2.0 (core); enterprise licence for `ee/` | [Site](https://mastra.ai) · [Repo](https://github.com/mastra-ai/mastra) |
| **LangGraph.js** | JavaScript port of LangGraph's stateful graph orchestration | TypeScript | MIT | [Docs](https://docs.langchain.com/oss/javascript/langgraph/overview) · [Repo](https://github.com/langchain-ai/langgraphjs) |
| **LangChain.js** | JavaScript edition of LangChain's integrations and `createAgent` | TypeScript | MIT | [Docs](https://docs.langchain.com/oss/javascript/langchain/overview) · [Repo](https://github.com/langchain-ai/langchainjs) |
| **VoltAgent** | Agent framework with supervisor/sub-agent orchestration, workflows, memory and a companion observability console | TypeScript | MIT | [Site](https://voltagent.dev) · [Repo](https://github.com/VoltAgent/voltagent) |
| **Cloudflare Agents SDK** | Stateful agents on Durable Objects with persistent storage, scheduling, WebSockets and MCP server hosting | TypeScript | MIT | [Docs](https://developers.cloudflare.com/agents/) · [Repo](https://github.com/cloudflare/agents) |
| **Inngest AgentKit** | Multi-agent networks with routers and shared state, deployable on Inngest's durable execution | TypeScript | Apache-2.0 | [Docs](https://agentkit.inngest.com) · [Repo](https://github.com/inngest/agent-kit) |
| **Convex Agent** | Agent component for Convex with persistent threads, message history and vector search | TypeScript | Apache-2.0 | [Docs](https://docs.convex.dev/agents) · [Repo](https://github.com/convex/agent) |
| **ElizaOS** | Plugin-based framework for autonomous, multi-platform social agents, popular in the crypto/Web3 community | TypeScript | MIT | [Repo](https://github.com/elizaOS/eliza) |
| **KaibanJS** | Kanban-inspired multi-agent framework for JavaScript, with a visual task board | JavaScript | MIT | [Site](https://www.kaibanjs.com/) · [Repo](https://github.com/kaiban-ai/KaibanJS) |

## Other languages

### Rust

| Framework | Description | Language | Licence | Links |
|---|---|---|---|---|
| **Rig** | Modular LLM applications in Rust: unified provider API, RAG, extraction and agents | Rust | MIT | [Site](https://rig.rs) · [Repo](https://github.com/0xPlaygrounds/rig) |
| **Swiftide** | Streaming indexing, query pipelines and agents for Rust | Rust | MIT | [Site](https://swiftide.rs) · [Repo](https://github.com/bosun-ai/swiftide) |
| **AutoAgents** | Multi-agent framework with an actor-based runtime, including WebAssembly targets | Rust | Apache-2.0 | [Docs](https://liquidos-ai.github.io/AutoAgents/) · [Repo](https://github.com/liquidos-ai/AutoAgents) |
| **langchain-rust** | Community Rust implementation of LangChain concepts | Rust | MIT | [Repo](https://github.com/Abraxas-365/langchain-rust) |

### Go

| Framework | Description | Language | Licence | Links |
|---|---|---|---|---|
| **ADK for Go** | Go edition of Google's Agent Development Kit (see Vendor SDKs) | Go | Apache-2.0 | [Repo](https://github.com/google/adk-go) |
| **Eino** | ByteDance/CloudWeGo framework of composable components, graph orchestration and agents | Go | Apache-2.0 | [Docs](https://www.cloudwego.io/docs/eino/) · [Repo](https://github.com/cloudwego/eino) |
| **LangChainGo** | Community Go port of LangChain | Go | MIT | [Docs](https://tmc.github.io/langchaingo/) · [Repo](https://github.com/tmc/langchaingo) |

### Java & Kotlin (JVM)

| Framework | Description | Language | Licence | Links |
|---|---|---|---|---|
| **Spring AI** | Spring's portable model, tool-calling, RAG, MCP and advisor abstractions for Java applications | Java | Apache-2.0 | [Site](https://spring.io/projects/spring-ai) · [Repo](https://github.com/spring-projects/spring-ai) |
| **LangChain4j** | Java library of model, embedding-store and tool integrations with declarative "AI services" and agentic workflows | Java | Apache-2.0 | [Docs](https://docs.langchain4j.dev) · [Repo](https://github.com/langchain4j/langchain4j) |
| **Quarkus LangChain4j** | Quarkus extension integrating LangChain4j with CDI, native compilation and dev tooling | Java | Apache-2.0 | [Docs](https://docs.quarkiverse.io/quarkus-langchain4j/dev/index.html) · [Repo](https://github.com/quarkiverse/quarkus-langchain4j) |
| **Embabel** | Agent framework from the creator of Spring that plans goal-directed flows (GOAP) over typed domain models | Kotlin, Java | Apache-2.0 | [Site](https://hub.embabel.com) · [Repo](https://github.com/embabel/embabel-agent) |
| **Koog** | JetBrains' Kotlin framework for agents, with graph strategies, multiplatform targets and persistence | Kotlin | Apache-2.0 | [Docs](https://docs.koog.ai) · [Repo](https://github.com/JetBrains/koog) |
| **ADK for Java** | Java edition of Google's Agent Development Kit | Java | Apache-2.0 | [Repo](https://github.com/google/adk-java) |

### .NET

| Framework | Description | Language | Licence | Links |
|---|---|---|---|---|
| **Microsoft Agent Framework** | First-class .NET edition of Microsoft's agent framework (see Vendor SDKs) | C# | MIT | [Docs](https://learn.microsoft.com/en-us/agent-framework/) · [Repo](https://github.com/microsoft/agent-framework) |
| **Microsoft.Extensions.AI** | Core .NET abstractions (`IChatClient`, embeddings, tool invocation) that Agent Framework and other libraries build on | C# | MIT | [Docs](https://learn.microsoft.com/en-us/dotnet/ai/microsoft-extensions-ai) · [Repo](https://github.com/dotnet/extensions) |
| **Semantic Kernel** | Microsoft's earlier enterprise SDK; superseded by Agent Framework | C#, Python, Java | MIT | [Repo](https://github.com/microsoft/semantic-kernel) |

### Elixir, Ruby and PHP

| Framework | Description | Language | Licence | Links |
|---|---|---|---|---|
| **Jido** | Agent framework built on OTP: agents as supervised processes with actions, signals and skills | Elixir | Apache-2.0 | [Site](https://jido.run) · [Repo](https://github.com/agentjido/jido) |
| **LangChain (Elixir)** | Elixir library for chat models, tools and chains, unrelated to the Python project apart from the name | Elixir | Apache-2.0 | [Docs](https://hexdocs.pm/langchain/) · [Repo](https://github.com/brainlid/langchain) |
| **RubyLLM** | Unified Ruby API for chat, tools, agents, embeddings and Rails integration | Ruby | MIT | [Site](https://rubyllm.com/) · [Repo](https://github.com/crmne/ruby_llm) |
| **Active Agent** | Rails framework that treats agents like controllers, with actions, views and callbacks | Ruby | MIT | [Docs](https://docs.activeagents.ai/) · [Repo](https://github.com/activeagents/activeagent) |
| **Neuron AI** | PHP agent framework with tools, RAG, workflows, memory and MCP | PHP | MIT | [Site](https://neuron-ai.dev) · [Repo](https://github.com/neuron-core/neuron-ai) |
| **Prism** | Unified LLM interface for Laravel, including tool calling and structured output | PHP | MIT | [Site](https://prismphp.com) · [Repo](https://github.com/prism-php/prism) |
| **LLPhant** | General-purpose PHP generative-AI framework inspired by LangChain | PHP | MIT | [Repo](https://github.com/LLPhant/LLPhant) |

## Low-code & visual builders

Visual canvases and self-hostable platforms for assembling agents and workflows. Several use "source-available" or modified open-source licences that restrict multi-tenant or competing hosted use; check before deploying.

| Framework | Description | Language | Licence | Links |
|---|---|---|---|---|
| **n8n** | Workflow-automation platform with a large integration library and AI agent, tool and memory nodes | TypeScript | Sustainable Use License (source-available) | [Site](https://n8n.io) · [Repo](https://github.com/n8n-io/n8n) |
| **Dify** | LLM application platform with visual agent and workflow builder, RAG pipeline, plugins and model management | Python, TypeScript | Modified Apache-2.0 (multi-tenant and branding restrictions) | [Site](https://dify.ai) · [Repo](https://github.com/langgenius/dify) |
| **Langflow** | Drag-and-drop builder for agents and RAG flows; flows can be served as APIs or MCP servers | Python | MIT | [Site](https://www.langflow.org) · [Repo](https://github.com/langflow-ai/langflow) |
| **Sim** | Open-source canvas for building, deploying and monitoring agent workflows | TypeScript | Apache-2.0 | [Site](https://www.sim.ai) · [Repo](https://github.com/simstudioai/sim) |
| **Activepieces** | Automation platform with AI agents and a large catalogue of pieces exposed as MCP servers | TypeScript | MIT (community edition); commercial `ee/` | [Site](https://www.activepieces.com) · [Repo](https://github.com/activepieces/activepieces) |
| **Coze Studio** | Open-source edition of ByteDance's Coze agent development platform, with visual workflows and plugins | Go, TypeScript | Apache-2.0 | [Repo](https://github.com/coze-dev/coze-studio) |
| **FastGPT** | Knowledge-base and visual workflow platform for question-answering agents | TypeScript | Modified Apache-2.0 | [Site](https://fastgpt.io) · [Repo](https://github.com/labring/FastGPT) |
| **MaxKB** | Enterprise agent and knowledge-base platform with a workflow engine | Python | GPL-3.0 | [Site](https://maxkb.cn) · [Repo](https://github.com/1Panel-dev/MaxKB) |
| **Botpress** | Platform for building and deploying conversational agents, with a visual studio | TypeScript | MIT | [Site](https://botpress.com) · [Repo](https://github.com/botpress/botpress) |
| **Rivet** | Visual AI programming environment and TypeScript runtime library from Ironclad | TypeScript | MIT | [Site](https://rivet.ironcladapp.com) · [Repo](https://github.com/Ironclad/rivet) |
| **Microsoft Copilot Studio** | Microsoft 365's hosted low-code builder for agents and agent flows | — (hosted) | Proprietary service | [Site](https://www.microsoft.com/en-us/microsoft-copilot/microsoft-copilot-studio) |
| **Flowise** ⚠️ | Visual builder for LLM flows and agents; archived August 2026 and end-of-life (see status notes) | TypeScript | Apache-2.0 | [Repo](https://github.com/FlowiseAI/Flowise) |

## Memory

Long-term memory layers that persist facts, preferences and history across sessions.

| Framework | Description | Language | Licence | Links |
|---|---|---|---|---|
| **Letta** (formerly MemGPT) | Stateful agents with self-editing, tiered memory; current development is in the `letta-code` harness and server | TypeScript, Python | Apache-2.0 | [Docs](https://docs.letta.com/) · [Repo](https://github.com/letta-ai/letta-code) · [Legacy server](https://github.com/letta-ai/letta) |
| **Mem0** | Memory layer that extracts, updates and retrieves user and agent memories; self-hosted or managed | Python, TypeScript | Apache-2.0 | [Site](https://mem0.ai) · [Repo](https://github.com/mem0ai/mem0) |
| **Graphiti** | Temporally aware knowledge-graph engine for agent memory, from Zep | Python | Apache-2.0 | [Docs](https://help.getzep.com/graphiti) · [Repo](https://github.com/getzep/graphiti) |
| **Zep** | Managed context-engineering and memory platform built on Graphiti; the repository now holds examples and integrations only | Python, TypeScript (SDKs) | Proprietary service; examples Apache-2.0 | [Docs](https://help.getzep.com) · [Repo](https://github.com/getzep/zep) |
| **Cognee** | Builds knowledge graphs plus vector memory from documents and conversations ("ECL" pipelines) | Python | Apache-2.0 | [Site](https://www.cognee.ai) · [Repo](https://github.com/topoteretes/cognee) |
| **LangMem** | LangChain's library for extracting, consolidating and recalling long-term memories in LangGraph agents | Python | MIT | [Docs](https://langchain-ai.github.io/langmem/) · [Repo](https://github.com/langchain-ai/langmem) |
| **Supermemory** | Memory and context engine with API, connectors and local deployment | TypeScript | MIT | [Docs](https://supermemory.ai/docs) · [Repo](https://github.com/supermemoryai/supermemory) |
| **MemOS** | "Memory operating system" for LLMs and agents with hybrid retrieval and skill reuse | Python | Apache-2.0 | [Site](https://memos.openmem.net) · [Repo](https://github.com/MemTensor/MemOS) |

## RAG & data

Retrieval, document processing and data frameworks that agents use as tools or context sources.

| Framework | Description | Language | Licence | Links |
|---|---|---|---|---|
| **LlamaIndex** | Data framework for document parsing, indexing, retrieval and event-driven agent workflows | Python | MIT | [Docs](https://developers.llamaindex.ai) · [Repo](https://github.com/run-llama/llama_index) · [Workflows](https://github.com/run-llama/llama-agents) |
| **Haystack** | deepset's framework of composable pipelines and agents for RAG and search, with Hayhooks for serving as REST/MCP | Python | Apache-2.0 | [Site](https://haystack.deepset.ai) · [Repo](https://github.com/deepset-ai/haystack) |
| **RAGFlow** | RAG engine with deep document understanding and built-in agent canvas | Python | Apache-2.0 | [Site](https://ragflow.io) · [Repo](https://github.com/infiniflow/ragflow) |
| **GraphRAG** | Microsoft Research's pipeline that builds a knowledge graph and community summaries for retrieval | Python | MIT | [Docs](https://microsoft.github.io/graphrag/) · [Repo](https://github.com/microsoft/graphrag) |
| **LightRAG** | Lightweight graph-plus-vector RAG from HKU | Python | MIT | [Repo](https://github.com/HKUDS/LightRAG) |
| **Docling** | Converts PDFs, Office files and images into structured documents for LLM pipelines (LF AI & Data) | Python | MIT | [Docs](https://docling-project.github.io/docling) · [Repo](https://github.com/docling-project/docling) |
| **txtai** | All-in-one embeddings database, semantic search, pipelines and agents | Python | Apache-2.0 | [Docs](https://neuml.github.io/txtai) · [Repo](https://github.com/neuml/txtai) |

## Structured output & optimisation

Libraries that constrain model output to schemas or optimise prompts and programs automatically.

| Framework | Description | Language | Licence | Links |
|---|---|---|---|---|
| **DSPy** | Declarative "programming, not prompting": modules and signatures compiled by optimisers (MIPRO, GEPA and others) | Python | MIT | [Site](https://dspy.ai) · [Repo](https://github.com/stanfordnlp/dspy) |
| **GEPA** | Reflective, evolutionary optimiser for prompts and code; usable inside DSPy or standalone | Python | MIT | [Docs](https://gepa-ai.github.io/gepa/) · [Repo](https://github.com/gepa-ai/gepa) |
| **Instructor** | Structured, validated outputs from LLM APIs using Pydantic models, with retries | Python (ports in TS, Go, Ruby and others) | MIT | [Docs](https://python.useinstructor.com/) · [Repo](https://github.com/567-labs/instructor) |
| **BAML** | Domain-specific language for typed LLM functions, compiled to client code for many languages, with schema-aligned parsing | BAML (Rust); clients for Python, TS, Go, Ruby and others | Apache-2.0 | [Site](https://boundaryml.com) · [Repo](https://github.com/BoundaryML/baml) |
| **Outlines** | Constrained decoding so outputs match JSON Schema, regex or grammars | Python | Apache-2.0 | [Docs](https://dottxt-ai.github.io/outlines/) · [Repo](https://github.com/dottxt-ai/outlines) |
| **XGrammar** | Fast grammar-constrained decoding engine used by vLLM, SGLang and other inference servers | C++, Python | Apache-2.0 | [Docs](https://xgrammar.mlc.ai/docs) · [Repo](https://github.com/mlc-ai/xgrammar) |
| **Guidance** | Interleaves generation, control flow and constraints in a single program | Python | MIT | [Repo](https://github.com/guidance-ai/guidance) |
| **TextGrad** | Optimises prompts and solutions by back-propagating LLM-written "textual gradients" | Python | MIT | [Site](http://textgrad.com/) · [Repo](https://github.com/zou-group/textgrad) |
| **Trace** | Microsoft Research's generative optimisation of agent code and parameters from execution traces | Python | MIT | [Docs](https://microsoft.github.io/Trace/) · [Repo](https://github.com/microsoft/Trace) |
| **AdalFlow** | PyTorch-like library for building and auto-optimising LLM pipelines | Python | MIT | [Docs](http://adalflow.sylph.ai/) · [Repo](https://github.com/SylphAI-Inc/AdalFlow) |

## Durable execution

Workflow engines that checkpoint each step so long-running agents survive crashes, deploys and waits for human input. Many agent frameworks (OpenAI Agents SDK, Pydantic AI, LangGraph, Mastra) integrate with these.

| Framework | Description | Language | Licence | Links |
|---|---|---|---|---|
| **Temporal** | Durable-execution platform with workflows as code; widely used to run agent loops reliably, with integrations for several agent SDKs | Go server; SDKs for Python, TS, Go, Java, .NET, Ruby, PHP | MIT | [Docs](https://docs.temporal.io) · [Repo](https://github.com/temporalio/temporal) |
| **Inngest** | Event-driven durable functions with step-level retries, flow control and AI step helpers | Go server; SDKs for TS, Python, Go | SSPL with delayed Apache-2.0 (server); SDKs vary | [Docs](https://www.inngest.com/docs) · [Repo](https://github.com/inngest/inngest) |
| **Restate** | Lightweight durable-execution runtime with virtual objects and durable promises | Rust server; SDKs for TS, Java, Kotlin, Python, Go, Rust | BSL 1.1 (server); SDKs MIT | [Docs](https://docs.restate.dev) · [Repo](https://github.com/restatedev/restate) |
| **DBOS** | Durable workflows as a library backed by Postgres, without a separate orchestrator | Python, TypeScript, Go, Java | MIT | [Docs](https://docs.dbos.dev) · [Python](https://github.com/dbos-inc/dbos-transact-py) · [TS](https://github.com/dbos-inc/dbos-transact-ts) |
| **Trigger.dev** | Durable background tasks and AI agents in TypeScript, with queues, retries and real-time streams | TypeScript | Apache-2.0 | [Site](https://trigger.dev) · [Repo](https://github.com/triggerdotdev/trigger.dev) |
| **Hatchet** | Postgres-backed orchestration engine for background tasks, agents and durable workflows | Go server; SDKs for Python, TS, Go | MIT | [Site](https://hatchet.run) · [Repo](https://github.com/hatchet-dev/hatchet) |
| **Vercel Workflow** | "use workflow" directive for durable, resumable TypeScript functions and agents | TypeScript | Apache-2.0 | [Docs](https://workflow-sdk.dev) · [Repo](https://github.com/vercel/workflow) |
| **Dapr Agents** | Agent framework on Dapr's actors and workflows for resilient, distributed agents (CNCF) | Python | Apache-2.0 | [Docs](https://docs.dapr.io/developing-applications/dapr-agents/) · [Repo](https://github.com/dapr/dapr-agents) |
| **Golem** | Agent-native platform with transparent durability for WebAssembly components | Rust | BSL 1.1 | [Docs](https://learn.golem.cloud/) · [Repo](https://github.com/golemcloud/golem) |
| **Akka SDK** | Lightbend's SDK for durable, distributed agents and services on the actor model | Java | BSL 1.1 | [Docs](https://doc.akka.io/sdk/index.html) · [Repo](https://github.com/akka/akka-sdk) |
| **Julep** | Agents as durable, composable dataflows that resume after crashes and restrict tool effects | Python | Apache-2.0 | [Docs](https://docs.julep.ai) · [Repo](https://github.com/julep-ai/julep) |

## Browser & computer use

Frameworks that let agents operate web browsers or full desktops. For hosted browser infrastructure and computer-use models see also [Agent](Agent).

| Framework | Description | Language | Licence | Links |
|---|---|---|---|---|
| **Browser Use** | Library that lets LLM agents control a browser via DOM extraction and actions, with a cloud option | Python | MIT | [Site](https://browser-use.com) · [Repo](https://github.com/browser-use/browser-use) |
| **Stagehand** | Browserbase's browser-automation SDK mixing code with natural-language `act`, `extract` and `agent` calls | TypeScript, Python | MIT | [Site](https://stagehand.dev) · [Repo](https://github.com/browserbase/stagehand) |
| **Playwright MCP** | Microsoft's MCP server exposing Playwright browser control via accessibility snapshots | TypeScript | Apache-2.0 | [Repo](https://github.com/microsoft/playwright-mcp) |
| **Skyvern** | Automates browser workflows with vision LLMs, a Playwright-compatible SDK and a no-code builder | Python | AGPL-3.0 | [Site](https://www.skyvern.com) · [Repo](https://github.com/Skyvern-AI/skyvern) |
| **Cua** | Open-source infrastructure for computer-use agents: sandboxed macOS/Linux/Windows VMs, SDK and benchmarks | Python, TypeScript, Swift | MIT | [Site](https://cua.ai) · [Repo](https://github.com/trycua/cua) |
| **Agent S** | Open-source agentic framework for operating a real GUI with mouse, keyboard and screen | Python | Apache-2.0 | [Repo](https://github.com/simular-ai/Agent-S) |
| **UI-TARS Desktop** | ByteDance's GUI agent application and Agent TARS stack built on UI-TARS vision-language models | TypeScript | Apache-2.0 | [Repo](https://github.com/bytedance/UI-TARS-desktop) |
| **UFO** | Microsoft's Windows desktop agent framework, extended to multi-device orchestration | Python | MIT | [Docs](https://microsoft.github.io/UFO/) · [Repo](https://github.com/microsoft/UFO) |
| **MagenticLite** (formerly Magentic-UI) | Microsoft research agent for browser and local-file tasks with human-in-the-loop controls and a VM sandbox | Python | MIT | [Repo](https://github.com/microsoft/magentic-ui) |
| **Steel** | Open-source browser API and sandbox for agents | TypeScript | Apache-2.0 | [Site](https://steel.dev) · [Repo](https://github.com/steel-dev/steel-browser) |
| **Notte** | Web-agent framework and cloud browser infrastructure | Python, TypeScript | SSPL | [Site](https://www.notte.cc/) · [Repo](https://github.com/nottelabs/notte) |
| **Nanobrowser** | Chrome extension running multi-agent web automation in the user's own browser | TypeScript | Apache-2.0 | [Site](https://nanobrowser.ai) · [Repo](https://github.com/nanobrowser/nanobrowser) |
| **Workflow Use** | Records browser tasks once and replays them as deterministic, self-healing workflows | Python | AGPL-3.0 | [Repo](https://github.com/browser-use/workflow-use) |
| **OpenAI CUA sample app** | Reference implementation of OpenAI's computer-use tool across browser and VM environments | TypeScript, Python | MIT | [Repo](https://github.com/openai/openai-cua-sample-app) |

## Voice & real-time

Frameworks for low-latency speech agents. Fuller coverage is on [Audio](Audio).

| Framework | Description | Language | Licence | Links |
|---|---|---|---|---|
| **Pipecat** | Pipeline framework for real-time voice and multimodal agents | Python | BSD-2-Clause | [Site](https://pipecat.ai) · [Repo](https://github.com/pipecat-ai/pipecat) |
| **LiveKit Agents** | Real-time voice, video and telephony agents on LiveKit's WebRTC infrastructure | Python, TypeScript | Apache-2.0 | [Docs](https://docs.livekit.io/agents) · [Repo](https://github.com/livekit/agents) |
| **TEN Framework** | Real-time multimodal conversational agent framework with graph-based extensions | C, C++, Python, Go | Modified Apache-2.0 | [Site](https://theten.ai) · [Repo](https://github.com/TEN-framework/ten-framework) |

## Status notes / deprecations

The landscape consolidated sharply during 2025–2026. Notable changes, as of October 2026:

- **AutoGen → Microsoft Agent Framework.** Microsoft Agent Framework reached 1.0 on 2 April 2026 as the successor to both AutoGen and Semantic Kernel, with official migration guides. The AutoGen README now marks the project archived and no longer maintained (no bug or security fixes); Semantic Kernel's README points users to Agent Framework. The community fork **AG2** continues the AutoGen 0.2 line independently.
- **Swarm → OpenAI Agents SDK.** OpenAI's experimental Swarm is replaced by the Agents SDK, which in April 2026 added a model-native harness and sandbox execution.
- **OpenAI Agent Builder shutting down.** OpenAI announced on 3 June 2026 that the visual Agent Builder (part of AgentKit) shuts down on 30 November 2026; OpenAI recommends the Agents SDK for code workflows and Workspace Agents in ChatGPT for no-code use. ChatKit remains available.
- **Claude Code SDK → Claude Agent SDK.** Renamed in 2025 to reflect general-purpose use; Anthropic added the hosted **Claude Managed Agents** (public beta, April 2026).
- **Strands Agents restructured.** The Python SDK repository was renamed `strands-agents/harness-sdk` and became a monorepo; the standalone `sdk-typescript` repository is archived and its code moved into the monorepo (September 2026).
- **Google ADK 2.0 and platform rename.** ADK 2.0 (May 2026) added a graph workflow runtime, with incompatible storage changes from 1.x. Vertex AI was rebranded the Gemini Enterprise Agent Platform at Cloud Next 2026, and Agentspace folded into Gemini Enterprise.
- **LangGraph Platform → LangSmith Deployment** (October 2025). LangChain and LangGraph reached 1.0 at the same time; `create_agent` replaced `create_react_agent`. The standalone `langchain-mcp-adapters` package is archived; MCP support now lives in `langchain[mcp]`.
- **Flowise wound down.** The Flowise team froze development in July 2026, archived the repository on 13 August 2026 and ended official support on 31 August 2026; the Apache-2.0 code remains available for forks.
- **LlamaIndex.TS deprecated.** The TypeScript port of LlamaIndex is archived; LlamaIndex points users to its Python library and LlamaCloud.
- **Llama Stack → OGX.** Meta's Llama Stack was renamed OGX ("Open GenAI Stack") and repositioned as a model-agnostic, OpenAI-compatible agent API server.
- **Letta moved to `letta-code`.** Active Letta development is now in the TypeScript `letta-ai/letta-code` repository; `letta-ai/letta` remains as the earlier Python server.
- **Zep Community Edition.** The `getzep/zep` repository now contains only examples and integrations for Zep Cloud; the open-source graph engine is **Graphiti**.
- **Renamed projects:** Phidata → Agno; MemGPT → Letta; Multi-Agent Orchestrator (AWS Labs) → Agent Squad (`2FastLabs/agent-squad`); Magentic-UI → MagenticLite; Atomic Agents moved to `Eigenwise/atomic-agents`; Firebase Genkit moved to `genkit-ai/genkit`; Motia now redirects to the `iii-hq/iii` runtime.
- **Archived or dormant (not listed above):** Microsoft TaskWeaver ⚠️ (archived 2026), Cohere Toolkit ⚠️ (archived 2026), Prefect ControlFlow ⚠️ (archived 2025; merged into Marvin), Transitive Bullshit's Agentic ⚠️ (archived February 2026), Browserbase Open Operator ⚠️ (archived), LaVague and SuperAGI (no activity since January 2025), LMQL (little activity since May 2025). Early autonomous-agent projects such as **AutoGPT** and **BabyAGI** are historically important but now function as a platform and an experimental playground respectively, rather than general frameworks.

## Choosing a framework

There is no single best framework; the right choice depends on the language, the hosting environment, and how much control is needed over the agent loop. A neutral starting guide:

- **Already committed to one model provider or cloud?** Start with that vendor's SDK (OpenAI Agents SDK, Claude Agent SDK, Google ADK, Microsoft Agent Framework, Strands) and its managed runtime; most still support other models.
- **Need an agent that edits files and runs commands out of the box?** Use a *harness* rather than a bare loop: Claude Agent SDK, OpenAI Agents SDK sandbox agents, Strands Harness, Deep Agents or Agent Framework's harness extensions.
- **Need explicit control over complex, branching, long-running workflows?** Graph or workflow frameworks (LangGraph, Agent Framework workflows, ADK 2.0 workflows, LlamaIndex Workflows, Mastra workflows), ideally backed by durable execution (Temporal, Restate, DBOS, Inngest).
- **Want a small, typed, testable codebase?** Pydantic AI, smolagents, AI SDK or Mirascope keep the loop close to plain code.
- **Role-based teams of agents?** CrewAI, AG2, CAMEL, AgentScope or MetaGPT. Note that multi-agent designs add cost and failure modes; a single agent with good tools is often sufficient.
- **TypeScript stack?** AI SDK for app integration and streaming UI; Mastra or VoltAgent for a fuller framework; LangGraph.js where LangChain compatibility matters; Cloudflare Agents or Convex Agent if already on those platforms.
- **JVM or .NET enterprise stack?** Spring AI, LangChain4j, Embabel or Koog on the JVM; Microsoft Agent Framework with Microsoft.Extensions.AI on .NET.
- **Non-developers building workflows?** n8n, Dify, Langflow or Sim; check the licence terms for multi-tenant or commercial hosting.
- **Agent quality depends on prompts and extraction?** Add DSPy/GEPA for optimisation and Instructor, BAML or Outlines for reliable structured output, regardless of the orchestration framework.
- **Long-term personalisation?** Add a memory layer (Mem0, Letta, Graphiti/Zep, Cognee, LangMem) rather than relying on the context window alone.
- **Avoiding lock-in:** prefer frameworks that support MCP for tools and A2A for inter-agent calls (see [Protocols](Protocols)), emit OpenTelemetry traces (see [Evaluation](Evaluation)), and keep business logic outside framework-specific abstractions.

---

**See also:** [Agent](Agent) · [Protocols](Protocols) · [Agent Applications](Applications) · [Evaluation](Evaluation) · [Models](Models) · [Audio](Audio) · [Curated Lists](Lists) · [Glossary](Glossary)

*Last reviewed: October 2026*

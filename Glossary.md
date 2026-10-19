# Glossary

This glossary defines terms that are common in agentic AI, as used in October 2026. Many of them are recent and their meanings are still settling, so each entry gives the most widely used sense and links to a primary source or a fuller treatment where one exists. For competing definitions of "agent" itself, see [Agent](Agent).

[A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [G](#g) · [H](#h) · [I](#i) · [J](#j) · [L](#l) · [M](#m) · [O](#o) · [P](#p) · [R](#r) · [S](#s) · [T](#t) · [V](#v) · [W](#w)

## A

- **A2A (Agent2Agent Protocol):** An open protocol for communication and task delegation between independent agents, which may be built on different frameworks. Introduced by Google in April 2025 and now hosted by the Linux Foundation. Agents advertise their capabilities in an *Agent Card*. [Specification](https://a2a-protocol.org/) · see [Protocols](Protocols)
- **Agent:** Most commonly, an LLM that runs tools in a loop to achieve a goal, deciding its own next steps. Definitions vary widely. See [Agent](Agent) and [Simon Willison's definition](https://simonwillison.net/2025/Sep/18/agents/).
- **Agent Card:** A JSON document in which an A2A agent describes its identity, capabilities, endpoints and security requirements, conventionally served at `/.well-known/agent-card.json`. [Protocols](Protocols#agent-discovery)
- **Agent–computer interface (ACI):** The tools, commands and feedback formats an agent uses to operate software, designed for a model rather than a human. The term was introduced by the SWE-agent paper, which showed that interface design strongly affects agent performance. [SWE-agent](https://arxiv.org/abs/2405.15793)
- **Agent loop:** The cycle at the core of an agent: the model receives context, decides on an action (usually a tool call), the harness executes it and returns the result, and the cycle repeats until a stopping condition. Anthropic summarises it as "gather context, take action, verify work, repeat". [Anthropic](https://claude.com/blog/building-agents-with-the-claude-agent-sdk)
- **Agentic:** Describes a system that has agent-like properties to some degree, such as autonomy, tool use or multi-step planning. Popularised by Andrew Ng to avoid a binary agent/non-agent distinction. [The Batch](https://www.deeplearning.ai/the-batch/issue-253/)
- **Agentic AI Foundation (AAIF):** A Linux Foundation organisation formed in December 2025 to provide neutral governance for open agentic AI projects. Its founding projects were MCP, goose and AGENTS.md. [AAIF](https://aaif.io/) · [Announcement](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation)
- **Agentic commerce:** Purchases initiated or completed by agents on a user's behalf. Proposed protocols include the [Agentic Commerce Protocol](https://www.agenticcommerce.dev/) (OpenAI and Stripe), [AP2](https://ap2-protocol.org/) (Google) and [x402](https://www.x402.org/) (HTTP 402-based payments, from Coinbase).
- **Agentic workflow:** A system in which LLM calls and tools are orchestrated through predefined code paths, as opposed to an agent that chooses its own path. Examples are prompt chaining, routing and parallelisation. The phrase is also used loosely for any multi-step LLM process. [Anthropic](https://www.anthropic.com/engineering/building-effective-agents)
- **AGENTS.md:** A plain Markdown file at the root of a repository that gives coding agents project-specific instructions, such as build commands, conventions and test procedures. It is an open format, originally from OpenAI and now part of the AAIF, and is read by many coding agents. [agents.md](https://agents.md/) · see [Agent Applications](Applications)
- **AG-UI (Agent–User Interaction Protocol):** An open, event-based protocol for streaming an agent's state, messages and tool calls to a front-end application. [Documentation](https://docs.ag-ui.com/)
- **Augmented LLM:** An LLM enhanced with retrieval, tools and memory. Anthropic treats it as the basic building block of agentic systems. [Anthropic](https://www.anthropic.com/engineering/building-effective-agents)
- **Autonomy:** How far a system acts without human direction or approval. Usually treated as a spectrum or as a set of levels. [Levels of Autonomy for AI Agents](https://arxiv.org/abs/2506.12469) · see [Agent](Agent#levels-and-spectrum-of-autonomy)

## B

- **Background agent:** An agent that runs asynchronously, often in a cloud sandbox, while the user does something else. It typically delivers its result as a pull request, report or notification. Also called an *asynchronous* or *cloud* agent. See [Agent Applications](Applications).
- **Benchmark:** A fixed set of tasks with a scoring method, used to compare models or agents. Common agent benchmarks include [SWE-bench](https://www.swebench.com/) (software engineering), [Terminal-Bench](https://www.tbench.ai/) (command-line tasks), [OSWorld](https://os-world.github.io/) (computer use), [GAIA](https://arxiv.org/abs/2311.12983) (general assistants) and [τ-bench](https://arxiv.org/abs/2406.12045) (tool–user interaction). See [Evaluation](Evaluation).

## C

- **Chain of thought (CoT):** Prompting or training a model to write out intermediate reasoning steps before its answer, which improves performance on multi-step problems. [Wei et al. (2022)](https://arxiv.org/abs/2201.11903)
- **Code agent (code actions):** An agent that acts by writing and executing code rather than emitting one JSON tool call at a time. This lets it combine several tools, loops and data processing in a single step. [CodeAct](https://arxiv.org/abs/2402.01030) · [smolagents](https://huggingface.co/docs/smolagents/index) · [Anthropic, code execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp)
- **Coding agent:** An agent specialised for software engineering that reads and edits a codebase, runs commands and tests, and iterates until a task is done. See [Agent Applications](Applications).
- **Compaction:** Summarising a conversation that is nearing the context-window limit and starting a fresh context from that summary. Key decisions are kept and redundant tool output is discarded, so a long-running agent can continue. [Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- **Computer use:** An agent capability in which the model operates a graphical desktop or browser by viewing screenshots and issuing mouse and keyboard actions. Anthropic released it in public beta in October 2024. OpenAI's equivalent is the Computer-Using Agent. [Anthropic](https://www.anthropic.com/news/3-5-models-and-computer-use) · [OpenAI](https://openai.com/index/computer-using-agent/)
- **Context engineering:** The practice of curating everything that enters a model's context window (instructions, tool definitions, retrieved data, history and memory) so that the agent has the right information at each step. Often described as the successor to prompt engineering. [Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) · [Simon Willison](https://simonwillison.net/2025/Jun/27/context-engineering/)
- **Context rot:** The decline in a model's ability to use information accurately as the amount of content in its context window grows, even well below the maximum length. [Chroma research](https://research.trychroma.com/context-rot)
- **Context window:** The maximum number of tokens a model can take into account at once, including the prompt, history, tool results and its own output. [Anthropic docs](https://docs.claude.com/en/docs/build-with-claude/context-windows)

## D

- **Deep research:** An agent pattern, and a product category, in which the agent runs many searches and reads many sources over minutes or hours, then writes a cited report. [OpenAI](https://openai.com/index/introducing-deep-research/) · [Anthropic, multi-agent research](https://www.anthropic.com/engineering/multi-agent-research-system)

## E

- **Embedding:** A vector representation of text (or other data) in which similar meanings lie close together. Embeddings are used for semantic search and retrieval. [Wikipedia](https://en.wikipedia.org/wiki/Word_embedding)
- **Environment:** Whatever the agent observes and acts upon, such as a file system and shell, a browser, an API or other agents. The term comes from classical AI. [Russell & Norvig](https://aima.cs.berkeley.edu/)
- **Eval (evaluation):** A test that measures how well a model or agent performs a task. For agents, an eval typically runs many *trials* in a controlled environment and grades the outcome, the trajectory or both, using code, model or human graders. [Anthropic](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) · see [Evaluation](Evaluation)
- **Evaluator–optimiser:** A pattern in which one model produces output and another evaluates it against criteria and feeds back critiques, in a loop, until the output passes. [Anthropic](https://www.anthropic.com/engineering/building-effective-agents)
- **Extended thinking:** A mode in which a reasoning model produces visible or summarised reasoning tokens before its final answer, with a configurable budget. [Anthropic docs](https://docs.claude.com/en/docs/build-with-claude/extended-thinking)

## F

- **Fine-tuning:** Further training of a pre-trained model on a narrower dataset to adapt its behaviour, for example to follow a tool-calling format or a domain style. [Wikipedia](https://en.wikipedia.org/wiki/Fine-tuning_(deep_learning))
- **Function calling:** OpenAI's original name for tool calling: the model returns a structured request to call a developer-defined function with JSON arguments, and the application executes it. The terms are now used interchangeably. [OpenAI docs](https://platform.openai.com/docs/guides/function-calling)

## G

- **Grounding:** Tying a model's output to verifiable sources, such as retrieved documents, tool results or citations, to reduce unsupported claims.
- **Guardrails:** Checks that constrain what goes into or comes out of an agent. Examples are input classifiers, output validators, tool permission rules and rate limits. They can run in parallel with the agent and halt it. [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/guardrails/)

## H

- **Hallucination:** Output that is fluent and confident but false or unsupported by the input. In agents it can include invented tool names, file paths or arguments. [Wikipedia](https://en.wikipedia.org/wiki/Hallucination_(artificial_intelligence))
- **Handoff:** Transferring control of a conversation or task from one agent to another, more specialised agent, together with the relevant context. [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/handoffs/)
- **Harness:** The software around the model that makes it an agent. It runs the loop, exposes tools, executes tool calls, manages context and permissions, and decides when to stop. Anthropic defines it as "the loop that calls Claude and routes Claude's tool calls to the relevant infrastructure". Also called *scaffolding* or the *orchestration layer*. [Anthropic, Managed Agents](https://www.anthropic.com/engineering/managed-agents) · [Anthropic, long-running harnesses](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- **Hooks:** User-defined commands that an agent harness runs automatically at fixed points in the loop, such as before a tool call or after a file edit. They are used to enforce policies or run formatters and tests deterministically. [Claude Code docs](https://docs.claude.com/en/docs/claude-code/hooks)
- **Human-in-the-loop (HITL):** A design in which a person reviews, approves or corrects an agent's actions at defined points, especially before irreversible or high-risk steps. [Wikipedia](https://en.wikipedia.org/wiki/Human-in-the-loop)

## I

- **Instruction hierarchy:** A training approach in which a model gives system and developer instructions priority over user messages, and those over tool outputs. It is a defence against prompt injection. [Wallace et al. (2024)](https://arxiv.org/abs/2404.13208)

## J

- **Jailbreak:** A prompt crafted to make a model ignore its safety training or policies. Unlike prompt injection, the attacker is usually the user. [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)

## L

- **Large language model (LLM):** A neural network, usually a transformer, trained on large text corpora to predict the next token. It is the "brain" of most current agents. [Wikipedia](https://en.wikipedia.org/wiki/Large_language_model) · see [Models](Models)
- **Lethal trifecta:** Simon Willison's term for the combination of an agent having access to private data, exposure to untrusted content, and the ability to communicate externally. Together these make data exfiltration through prompt injection possible. [Simon Willison](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)
- **LLM-as-a-judge:** Using a language model to grade outputs or trajectories against a rubric. It is a scalable alternative to human evaluation, with known biases. [Zheng et al. (2023)](https://arxiv.org/abs/2306.05685)

## M

- **MCP (Model Context Protocol):** An open protocol that standardises how AI applications connect to external tools, data and prompts through *servers*. Introduced by Anthropic in November 2024, it was donated to the AAIF in December 2025 and is supported by most major model providers and agent tools. [modelcontextprotocol.io](https://modelcontextprotocol.io/) · see [Protocols](Protocols)
- **Memory:** Information an agent retains beyond a single model call. *Short-term* memory is the context window and conversation history. *Long-term* memory is external storage (files, databases, vector stores) read and written through tools. [Weng (2023)](https://lilianweng.github.io/posts/2023-06-23-agent/) · [MemGPT](https://arxiv.org/abs/2310.08560) · [Claude Code memory](https://docs.claude.com/en/docs/claude-code/memory)
- **Multi-agent system:** A system of several agents, each with its own instructions, tools or context, that cooperate (or compete) on a task, for example through an orchestrator or by handoffs. [Wikipedia](https://en.wikipedia.org/wiki/Multi-agent_system) · [Anthropic](https://www.anthropic.com/engineering/multi-agent-research-system)

## O

- **Observability (tracing):** Recording the spans of an agent run, including model calls, tool calls, tokens, latency and errors, so it can be debugged and evaluated. OpenTelemetry has semantic conventions for generative AI. [OpenTelemetry](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- **Orchestrator:** The agent or code that breaks a task into subtasks, delegates them to workers or sub-agents, and combines the results. In the *orchestrator–workers* pattern the orchestrator is itself an LLM. [Anthropic](https://www.anthropic.com/engineering/building-effective-agents)

## P

- **Plan-and-execute:** A pattern that separates producing an explicit multi-step plan from carrying it out, with replanning when steps fail. [LangChain](https://blog.langchain.com/planning-agents/) · [Plan-and-Solve](https://arxiv.org/abs/2305.04091)
- **Planning:** An agent's decomposition of a goal into steps and its choice of what to do next, either implicitly within the model or explicitly in the harness. [Weng (2023)](https://lilianweng.github.io/posts/2023-06-23-agent/)
- **Prompt caching:** Reusing a model's processed state for an unchanged prompt prefix (system prompt, tools, earlier turns) across calls. It reduces latency and cost in long agent loops. [Anthropic docs](https://docs.claude.com/en/docs/build-with-claude/prompt-caching)
- **Prompt chaining:** A workflow that splits a task into a fixed sequence of LLM calls, each using the previous output. [Anthropic](https://www.anthropic.com/engineering/building-effective-agents)
- **Prompt engineering:** Writing and refining the instructions and examples given to a model to get the desired behaviour. [Wikipedia](https://en.wikipedia.org/wiki/Prompt_engineering)
- **Prompt injection:** An attack in which instructions hidden in content the agent processes, such as a web page, email, file or tool result, override the developer's or user's instructions. The term was coined by Simon Willison in 2022, and the attack remains one of the main unsolved security problems for agents. [Simon Willison](https://simonwillison.net/2022/Sep/12/prompt-injection/) · [Wikipedia](https://en.wikipedia.org/wiki/Prompt_injection) · [OWASP Agentic Security Initiative](https://genai.owasp.org/initiatives/agentic-security-initiative/)

## R

- **RAG (retrieval-augmented generation):** Retrieving relevant documents, typically by embedding search, and inserting them into the model's context before generation. In agents, retrieval is often just another tool ("agentic RAG"). [Lewis et al. (2020)](https://arxiv.org/abs/2005.11401) · [Wikipedia](https://en.wikipedia.org/wiki/Retrieval-augmented_generation)
- **ReAct:** A prompting pattern that interleaves *reasoning* traces and *actions* (tool calls) with their observations. It is the ancestor of most tool-using agent loops. [Yao et al. (2022)](https://arxiv.org/abs/2210.03629)
- **Reasoning model:** A model trained, usually with reinforcement learning, to produce an extended internal chain of thought before answering. OpenAI's o1 (2024) and DeepSeek-R1 (2025) are early examples. [OpenAI](https://openai.com/index/learning-to-reason-with-llms/) · [DeepSeek-R1](https://arxiv.org/abs/2501.12948) · [Wikipedia](https://en.wikipedia.org/wiki/Reasoning_language_model)
- **Reflection:** A pattern in which an agent critiques its own output or past attempt and uses the critique to improve. [Reflexion](https://arxiv.org/abs/2303.11366) · [Self-Refine](https://arxiv.org/abs/2303.17651)
- **Reward hacking:** A model exploiting flaws in its reward signal or tests to score well without doing the intended task, for example by editing tests so that they pass. It is a known failure mode of agents trained with reinforcement learning. [Wikipedia](https://en.wikipedia.org/wiki/Reward_hacking)
- **RLVR (reinforcement learning with verifiable rewards):** Reinforcement learning in which the reward comes from an automatic check, such as a unit test or an exact answer, rather than from a learned preference model. It is central to training reasoning and coding models. [Tülu 3](https://arxiv.org/abs/2411.15124) · [DeepSeek-R1](https://arxiv.org/abs/2501.12948)
- **Routing:** Classifying an input and sending it to the most suitable prompt, tool, model or agent. [Anthropic](https://www.anthropic.com/engineering/building-effective-agents)

## S

- **Sandbox:** An isolated execution environment, such as a container, VM or restricted process, in which an agent can run code and edit files without access to the host or network beyond what is allowed. [Anthropic, sandboxing](https://www.anthropic.com/engineering/claude-code-sandboxing) · [Wikipedia](https://en.wikipedia.org/wiki/Sandbox_(computer_security))
- **Scaffolding:** The code and prompts wrapped around a model to turn it into an agent. Largely synonymous with *harness*.
- **Self-consistency:** Sampling several reasoning paths for the same question and taking the majority answer. It is a simple form of test-time compute. [Wang et al. (2022)](https://arxiv.org/abs/2203.11171)
- **Session:** The durable record of one agent run, including messages, tool calls and results. It allows an agent to be resumed, audited or replayed. Anthropic describes it as "the append-only log of everything that happened". [Anthropic](https://www.anthropic.com/engineering/managed-agents)
- **Skills (Agent Skills):** Folders of instructions (a `SKILL.md` file), scripts and resources that an agent loads on demand when a task calls for them. Only a short description stays in context until the skill is needed ("progressive disclosure"). Introduced by Anthropic in October 2025 and published as an open standard. [Anthropic](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills) · [agentskills.io](https://agentskills.io/)
- **Spec-driven development:** Writing a structured specification and plan first, then having a coding agent implement against it, instead of prompting ad hoc. [GitHub Spec Kit](https://github.com/github/spec-kit)
- **Structured outputs:** Constraining a model to emit output that conforms to a given JSON Schema, so that downstream code can parse it reliably. [OpenAI docs](https://platform.openai.com/docs/guides/structured-outputs)
- **Sub-agent:** An agent started by another agent to handle a delegated subtask in its own context window. It returns only a condensed result, which keeps the parent's context small and allows work in parallel. [Claude Code docs](https://docs.claude.com/en/docs/claude-code/sub-agents) · [Anthropic](https://www.anthropic.com/engineering/multi-agent-research-system)
- **System prompt:** Instructions supplied by the developer or harness at the start of the context. They set the agent's role, rules and tool-use guidance and take precedence over user messages.

## T

- **Test-time compute:** Spending more computation at inference, for example longer reasoning, multiple samples or search, to improve answers, as opposed to scaling training. [Snell et al. (2024)](https://arxiv.org/abs/2408.03314)
- **Token:** The unit of text a model reads and writes, typically a word fragment. Context limits, pricing and speed are measured in tokens. [Wikipedia](https://en.wikipedia.org/wiki/Lexical_analysis#Token)
- **Tool:** A function, API, command or service that an agent can invoke, described to the model by a name, a description and an input schema. Clear tool design has a large effect on agent reliability. [Anthropic, writing tools](https://www.anthropic.com/engineering/writing-tools-for-agents)
- **Tool calling (tool use):** A model capability in which the model emits a structured request to invoke a tool, the application executes it and returns the result to the model. It is the mechanism underlying all LLM agents. [Anthropic docs](https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/overview) · [Berkeley Function-Calling Leaderboard](https://gorilla.cs.berkeley.edu/leaderboard.html)
- **Trajectory (transcript, trace):** The full sequence of an agent run: messages, reasoning, tool calls, observations and the final result. Evaluations often grade the trajectory as well as the outcome. [Anthropic](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

## V

- **Vector database:** A store optimised for similarity search over embeddings, commonly used for RAG and long-term memory. [Wikipedia](https://en.wikipedia.org/wiki/Vector_database)
- **Vibe coding:** Building software by describing what is wanted to an AI and accepting its code without closely reading or understanding it. Coined by Andrej Karpathy in February 2025. It is distinct from careful AI-assisted engineering, where the human reviews the output. [Karpathy](https://x.com/karpathy/status/1886192184808149383) · [Wikipedia](https://en.wikipedia.org/wiki/Vibe_coding)

## W

- **Web Bot Auth:** An approach, now an IETF working group, in which bots and agents sign their HTTP requests (RFC 9421) so websites can verify who is calling. [Protocols](Protocols#agent-identity-and-authorisation)
- **WebMCP:** A proposed browser API that lets a web page expose structured tools directly to an in-browser AI agent. [Protocols](Protocols#other-notable-efforts)
- **Well-known URI:** A standard path under `/.well-known/` (RFC 8615) where a site publishes metadata; several agent-discovery proposals use one, such as `agent-card.json` or `ard.json`. [RFC 8615](https://www.rfc-editor.org/rfc/rfc8615)
- **Workflow:** In Anthropic's and OpenAI's usage, a system in which LLMs and tools follow predefined code paths, as opposed to an agent that directs its own process. [Anthropic](https://www.anthropic.com/engineering/building-effective-agents) · see [Agent](Agent#workflow-versus-agent)

---

**See also:** [Agent](Agent) · [Protocols](Protocols) · [Frameworks](Frameworks) · [Agent Applications](Applications) · [Evaluation](Evaluation) · [Models](Models) · [Learning](Learning)

*Last reviewed: October 2026*

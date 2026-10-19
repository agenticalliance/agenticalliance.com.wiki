# Agent Applications

This page covers AI agents that are deployed as finished products, as opposed to the [Frameworks](Frameworks) used to build them. Coding agents are the most mature and widely used category, followed by computer-use and browser agents, deep research agents, general-purpose personal assistants and enterprise agent platforms. Products in this field are renamed, merged and retired often; entries below reflect their state in October 2026, and a short list of recent retirements is given at the end of each section. Within each table, entries are listed roughly by prominence. Inclusion is not an endorsement.

**Type** column: *Open source* means an OSI-approved licence; *Source-available* means the code is public under a restrictive licence; *Commercial* means a proprietary product or service (it may still have open-source components).

## Coding agents

Agents that read a codebase, edit files, run commands and tests, and open pull requests. They differ mainly in where they run: in a terminal, inside an editor, or asynchronously in the cloud. Most vendors now ship the same agent across several of these surfaces. For benchmarks such as SWE-bench and Terminal-Bench, see [Evaluation](Evaluation).

### Terminal and CLI agents

| Name | Description | Type | Links |
|---|---|---|---|
| **Claude Code** | Anthropic's agentic coding tool; runs in the terminal, IDEs, the Claude desktop app, web and Slack, with sub-agents, hooks, skills and MCP support | Commercial | [Site](https://claude.com/product/claude-code) · [Docs](https://code.claude.com/docs/en/overview) · [Repo](https://github.com/anthropics/claude-code) |
| **OpenAI Codex CLI** | OpenAI's local terminal coding agent; part of the Codex family that also spans the IDE extension, Codex Cloud and the ChatGPT apps | Open source (Apache-2.0) | [Docs](https://developers.openai.com/codex) · [Repo](https://github.com/openai/codex) |
| **Gemini CLI** | Google's terminal agent for Gemini models, with built-in tools, MCP and extensions | Open source (Apache-2.0) | [Site](https://geminicli.com) · [Repo](https://github.com/google-gemini/gemini-cli) |
| **GitHub Copilot CLI** | Copilot's agent in the terminal, with plan and autopilot modes and hand-off to the Copilot cloud agent | Commercial | [Docs](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/overview) · [Repo](https://github.com/github/copilot-cli) |
| **OpenCode** | Provider-agnostic terminal coding agent with a TUI, client/server design and desktop app | Open source (MIT) | [Site](https://opencode.ai) · [Repo](https://github.com/anomalyco/opencode) |
| **Amp** | Coding agent available as a CLI, web interface and desktop app, with remote control of agents from a phone | Commercial | [Site](https://ampcode.com) |
| **Aider** | Long-running pioneer of terminal pair programming; git-native, works with most model providers | Open source (Apache-2.0) | [Site](https://aider.chat) · [Repo](https://github.com/Aider-AI/aider) |
| **goose** | General-purpose local agent originally from Block, now hosted by the Agentic AI Foundation; CLI and desktop app, MCP-based extensions | Open source (Apache-2.0) | [Docs](https://goose-docs.ai) · [Repo](https://github.com/aaif-goose/goose) |
| **Qwen Code** | Alibaba's terminal agent, forked from Gemini CLI and tuned for Qwen coder models | Open source (Apache-2.0) | [Docs](https://qwenlm.github.io/qwen-code-docs/) · [Repo](https://github.com/QwenLM/qwen-code) |
| **Kimi Code CLI** | Moonshot AI's terminal agent for Kimi models; replaced the earlier Python Kimi CLI (now archived) | Open source (MIT) | [Docs](https://moonshotai.github.io/kimi-code/) · [Repo](https://github.com/MoonshotAI/kimi-code) |
| **Mistral Vibe** | Mistral AI's minimal CLI coding agent | Open source (Apache-2.0) | [Site](https://mistral.ai/products/vibe) · [Repo](https://github.com/mistralai/mistral-vibe) |
| **Crush** | Terminal coding agent from Charm, with multi-model sessions, LSP integration and MCP | Source-available (FSL-1.1-MIT) | [Repo](https://github.com/charmbracelet/crush) |
| **Auggie** | Augment Code's agent in the terminal, using Augment's codebase context engine | Commercial | [Docs](https://docs.augmentcode.com/cli/overview) · [Repo](https://github.com/augmentcode/auggie) |
| **Cursor CLI** | Terminal version of the Cursor agent, usable in scripts and CI | Commercial | [Site](https://cursor.com/cli) |
| **Warp** | Agentic development environment that grew out of a terminal; also offers an agent CLI and infrastructure for running fleets of cloud agents | Open source terminal (AGPL-3.0); commercial services | [Site](https://www.warp.dev) · [Repo](https://github.com/warpdotdev/warp) |
| **Letta Code** | Coding agent built on Letta's stateful agents, with persistent memory across sessions | Open source (Apache-2.0) | [Repo](https://github.com/letta-ai/letta-code) |
| **gptme** | Long-standing personal terminal agent with local tools (shell, code execution, browsing) | Open source (MIT) | [Repo](https://github.com/gptme/gptme) |
| **Open Interpreter** | Early natural-language interface to the computer, now positioned as a coding agent for open-weight models | Open source (Apache-2.0) | [Repo](https://github.com/openinterpreter/openinterpreter) |
| **mini-SWE-agent** | Roughly 100-line reference agent from the SWE-bench team, widely used as a research baseline | Open source (MIT) | [Repo](https://github.com/SWE-agent/mini-swe-agent) · [SWE-agent](https://github.com/SWE-agent/SWE-agent) |

### IDE and editor agents

| Name | Description | Type | Links |
|---|---|---|---|
| **Cursor** | VS Code-derived AI editor with an agents-first workspace, parallel local and cloud agents, and in-house Composer models | Commercial | [Site](https://cursor.com) · [Docs](https://cursor.com/docs) |
| **GitHub Copilot (agent mode)** | Agent mode in VS Code, Visual Studio, JetBrains IDEs, Xcode and others; GitHub's Agent HQ also exposes third-party coding agents inside Copilot | Commercial | [Site](https://github.com/features/copilot) · [Docs](https://docs.github.com/en/copilot) |
| **Devin Desktop** (formerly Windsurf) | Cognition's AI editor; Windsurf was renamed in 2026 and windsurf.com now redirects to Devin | Commercial | [Site](https://devin.ai/desktop) |
| **Google Antigravity** | Google's agent-first IDE with an agent manager for running several agents across editor, terminal and browser | Commercial | [Site](https://antigravity.google) · [Docs](https://antigravity.google/docs) |
| **Kiro** | AWS's agentic IDE and CLI built around spec-driven development (requirements, design, tasks) and hooks | Commercial | [Site](https://kiro.dev) · [Docs](https://kiro.dev/docs/) |
| **Cline** | Autonomous coding agent for VS Code and JetBrains, also available as a CLI and SDK; bring-your-own model | Open source (Apache-2.0) | [Site](https://cline.bot) · [Repo](https://github.com/cline/cline) |
| **Kilo Code** | Agentic engineering platform that began as a fork of Cline and Roo Code; VS Code, JetBrains, CLI and cloud agents | Open source (MIT) | [Site](https://kilo.ai) · [Repo](https://github.com/Kilo-Org/kilocode) |
| **Zed** | High-performance Rust editor with a built-in agent and the Agent Client Protocol (ACP) for plugging in external agents such as Claude Code or Gemini CLI | Open source (GPL-3.0) | [Site](https://zed.dev) · [Repo](https://github.com/zed-industries/zed) |
| **JetBrains Junie** | JetBrains' coding agent for its IDEs, also available from the terminal and CI | Commercial | [Site](https://junie.jetbrains.com) · [Repo](https://github.com/JetBrains/junie) |
| **Augment Code** | Agent for VS Code and JetBrains IDEs focused on large codebases, built on a semantic context engine | Commercial | [Site](https://www.augmentcode.com) |
| **Continue** | Open-source coding agent for VS Code, JetBrains and the CLI, with configurable models and rules | Open source (Apache-2.0) | [Docs](https://docs.continue.dev) · [Repo](https://github.com/continuedev/continue) |
| **Trae** | ByteDance's AI IDE with an autonomous agent mode; its agent core is published separately | Commercial; agent open source (MIT) | [Site](https://www.trae.ai) · [Trae Agent](https://github.com/bytedance/trae-agent) |
| **Qoder** | Alibaba's agentic IDE with codebase indexing and autonomous agent modes | Commercial | [Site](https://qoder.com) |
| **Tabby** | Self-hosted coding assistant server with IDE extensions | Open source (Apache-2.0; enterprise directory separate) | [Repo](https://github.com/TabbyML/tabby) |

### Cloud and asynchronous agents

Agents that take a task (often from an issue tracker or chat), work in a remote sandbox, and return a pull request.

| Name | Description | Type | Links |
|---|---|---|---|
| **Codex Cloud** | OpenAI's cloud coding agent; each task runs in its own container with the repository, launched from ChatGPT, the IDE extension, the CLI or GitHub | Commercial | [Docs](https://developers.openai.com/codex) |
| **GitHub Copilot cloud agent** (formerly Copilot coding agent) | Works on assigned issues in a GitHub Actions environment and opens pull requests; no longer limited to PR workflows | Commercial | [Docs](https://docs.github.com/en/copilot) · [Agents](https://github.com/features/copilot/agents) |
| **Claude Code on the web** | Runs Claude Code sessions in Anthropic-managed cloud sandboxes, from the browser, mobile app or Slack; also usable in CI via a GitHub Action | Commercial | [Docs](https://code.claude.com/docs/en/overview) · [Action](https://github.com/anthropics/claude-code-action) |
| **Cursor cloud agents** | Cursor agents running in Cursor-managed VMs, launched from the editor, web, mobile, Slack or Jira | Commercial | [Docs](https://cursor.com/docs/cloud-agent) |
| **Jules** | Google's asynchronous coding agent; clones a repository into a cloud VM, plans, and returns a pull request | Commercial | [Site](https://jules.google) · [Docs](https://jules.google/docs) |
| **Devin** | Cognition's autonomous software engineering agent, working in its own cloud environment with shell, editor and browser | Commercial | [Site](https://devin.ai) · [Docs](https://docs.devin.ai) |
| **Factory** | "Droids" for coding, review, migration and incident tasks, usable from CLI, IDE, Slack and issue trackers | Commercial | [Site](https://factory.com) · [Docs](https://docs.factory.com) |
| **OpenHands** (formerly OpenDevin) | Open-source agent platform with GUI, CLI, SDK and a hosted cloud; one of the most widely used open coding agents in research | Open source (MIT) | [Site](https://www.openhands.dev) · [Repo](https://github.com/OpenHands/OpenHands) · [SDK](https://github.com/OpenHands/software-agent-sdk) |
| **Roomote** | Cloud coding agent from the team that built Roo Code | Commercial | [Site](https://roomote.dev) |
| **PR-Agent** | Open-source pull-request review agent (originally from Qodo, now community-maintained) | Open source (MIT) | [Repo](https://github.com/The-PR-Agent/pr-agent) |

### App builders ("vibe coding")

Agents that build and deploy full web or mobile apps from natural-language prompts, aimed at non-developers as well as developers.

| Name | Description | Type | Links |
|---|---|---|---|
| **Lovable** | Prompt-to-app builder generating full-stack web apps with hosting and database integration | Commercial | [Site](https://lovable.dev) · [Docs](https://docs.lovable.dev) |
| **Replit Agent** | Agent inside Replit's cloud IDE that builds, tests and deploys apps end to end | Commercial | [Site](https://replit.com/products/agent) |
| **v0** | Vercel's agent for building full-stack web apps, deployed on Vercel | Commercial | [Site](https://v0.app) |
| **Bolt** | StackBlitz's in-browser app builder running on WebContainers; the original open-source bolt.new repo is no longer updated | Commercial | [Site](https://bolt.new) · [Repo (2024)](https://github.com/stackblitz/bolt.new) |
| **Google AI Studio (Build)** | Prompt-to-app mode in Google AI Studio; Google's designated successor to Firebase Studio for browser-based prototyping | Commercial | [Site](https://aistudio.google.com) |
| **Base44** | Prompt-to-app builder with built-in backend, owned by Wix | Commercial | [Site](https://base44.com) |
| **Chef** | Convex's app builder that generates apps with a Convex backend | Open source (Apache-2.0) | [Site](https://chef.convex.dev) · [Repo](https://github.com/convex/chef) |
| **Dyad** | Local, open-source desktop app builder; bring-your-own model | Open source (Apache-2.0; pro features separate) | [Site](https://www.dyad.sh) · [Repo](https://github.com/dyad-sh/dyad) |

### Retired or renamed (coding)

- **Roo Code**: the Roo Code extension (itself a fork of Cline) was discontinued in 2026 and its repository archived ⚠️; the team moved to Roomote. [Repo](https://github.com/RooCodeInc/Roo-Code)
- **Windsurf**: renamed Devin Desktop by Cognition in 2026 (see above).
- **Firebase Studio**: Google has announced a shutdown in 2027, with users directed to Google AI Studio and Antigravity. [Site](https://firebase.studio)
- **Void editor**: open-source Cursor alternative; repository archived ⚠️. [Repo](https://github.com/voideditor/void)
- **Kimi CLI (Python)**: archived ⚠️ in favour of Kimi Code CLI. [Repo](https://github.com/MoonshotAI/kimi-cli)
- Historically important: **smol developer** and **Devika** (2023-2024 open-source autonomous coders, no longer active).

## Computer-use and browser agents

Agents that operate graphical interfaces (screens, browsers, desktop apps) through screenshots and mouse/keyboard actions or the browser DOM. The category splits into model capabilities exposed by APIs, consumer agents inside assistants and browsers, and open-source tooling.

### Model APIs and assistant features

| Name | Description | Type | Links |
|---|---|---|---|
| **Claude computer use** | Tool in the Claude API that lets Claude control a desktop via screenshots, mouse and keyboard | Commercial | [Docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool) |
| **Claude in Chrome** | Anthropic's Chrome extension in which Claude navigates sites, clicks and fills forms on the user's behalf | Commercial | [Site](https://claude.com/claude-in-chrome) |
| **OpenAI computer use** | Computer-use tool in the OpenAI API (the model behind the former Operator), usable with the Agents SDK | Commercial | [Docs](https://developers.openai.com/api/docs/guides/tools-computer-use) |
| **ChatGPT Work** | Agent in ChatGPT, built on Codex, that works across the user's apps, files and a virtual browser for long multi-step tasks; successor to ChatGPT agent and Operator | Commercial | [Site](https://chatgpt.com) |
| **Gemini computer use** | Gemini API model and tool for browser and mobile UI control | Commercial | [Docs](https://ai.google.dev/gemini-api/docs/computer-use) · [Announcement](https://blog.google/technology/google-deepmind/gemini-computer-use-model/) |
| **Gemini in Chrome (auto browse)** | Gemini side panel in Chrome that can click, scroll and fill in forms to complete multi-step tasks; absorbed the Project Mariner work | Commercial | [Coverage](https://9to5google.com/2026/01/28/chrome-gemini-auto-browse/) |
| **Amazon Nova Act** | AWS service and SDK for building agents that perform actions in a web browser | Commercial | [Site](https://nova.amazon.com/act) |

### Agentic browsers

| Name | Description | Type | Links |
|---|---|---|---|
| **Comet** | Perplexity's Chromium-based browser with a built-in assistant that can carry out tasks across tabs | Commercial (free) | [Site](https://www.perplexity.ai/comet) |
| **Microsoft Edge Copilot Mode** | Agentic mode in Edge in which Copilot can see open tabs and perform actions | Commercial | [Site](https://www.microsoft.com/en-us/edge/copilot-mode) |
| **Dia** | The Browser Company's AI browser, now owned by Atlassian and positioned as a browser for work; macOS | Commercial | [Site](https://www.diabrowser.com) |
| **Opera Neon** | Opera's agentic browser that can perform tasks and build content on the user's behalf | Commercial | [Site](https://www.operaneon.com) |

### Open-source tooling and models

| Name | Description | Type | Links |
|---|---|---|---|
| **Browser Use** | Python library that makes websites accessible to LLM agents; also offers a hosted cloud | Open source (MIT) | [Site](https://browser-use.com) · [Repo](https://github.com/browser-use/browser-use) |
| **Stagehand** | Browserbase's SDK mixing code with natural-language browser actions (act, extract, observe) | Open source (MIT) | [Site](https://www.stagehand.dev) · [Repo](https://github.com/browserbase/stagehand) |
| **Skyvern** | Browser workflow automation combining LLMs and computer vision | Open source (AGPL-3.0) | [Site](https://www.skyvern.com) · [Repo](https://github.com/Skyvern-AI/skyvern) |
| **Cua** | Sandboxes, drivers and benchmarks for computer-use agents across macOS, Linux and Windows | Open source (MIT) | [Site](https://cua.ai) · [Repo](https://github.com/trycua/cua) |
| **UI-TARS Desktop** | ByteDance's multimodal agent stack for desktop and browser control, built on UI-TARS models | Open source (Apache-2.0) | [Repo](https://github.com/bytedance/UI-TARS-desktop) |
| **Agent S** | Simular's open framework for agents that use computers like a human; strong results on OSWorld | Open source (Apache-2.0) | [Repo](https://github.com/simular-ai/Agent-S) |
| **Magentic-UI** | Microsoft Research's human-centred web agent interface with co-planning and action approval | Open source (MIT) | [Repo](https://github.com/microsoft/magentic-ui) |
| **Fara** | Microsoft's family of small computer-use agent models | Open source (MIT) | [Repo](https://github.com/microsoft/fara) |
| **Nanobrowser** | Chrome extension for multi-agent web automation using the user's own API keys | Open source (Apache-2.0) | [Site](https://nanobrowser.ai) · [Repo](https://github.com/nanobrowser/nanobrowser) |

### Retired or renamed (computer use)

- **OpenAI Operator**: standalone research preview retired in 2025, merged into ChatGPT agent; **ChatGPT agent** was in turn superseded by ChatGPT Work in 2026.
- **ChatGPT Atlas**: OpenAI's agentic browser (launched October 2025) was shut down in August 2026 as OpenAI consolidated ChatGPT, Codex and Atlas into one desktop app. [Wikipedia](https://en.wikipedia.org/wiki/ChatGPT_Atlas)
- **Project Mariner**: Google DeepMind's browser-agent prototype, discontinued in May 2026; its capabilities moved into Gemini Agent, Chrome and AI Mode. [Wikipedia](https://en.wikipedia.org/wiki/Project_Mariner)

## Deep research agents

Agents that plan a research question, run many searches and page reads over minutes, and produce a cited report. Most frontier assistants now include such a mode.

| Name | Description | Type | Links |
|---|---|---|---|
| **OpenAI deep research** | Multi-step web research mode in ChatGPT, also available through the API | Commercial | [Announcement](https://openai.com/index/introducing-deep-research/) |
| **Gemini Deep Research** | Research agent in the Gemini app that produces reports from web and Workspace sources; available to developers through the Gemini API | Commercial | [Site](https://gemini.google/overview/deep-research/) · [API](https://ai.google.dev/gemini-api/docs/deep-research) |
| **Claude Research** | Agentic search mode in Claude that runs multiple searches across the web and connected tools such as Google Workspace | Commercial | [Docs](https://support.claude.com/en/articles/11088861-using-research-on-claude) · [Announcement](https://www.anthropic.com/news/research) |
| **Perplexity Deep Research** | Perplexity's research mode producing long cited reports | Commercial | [Announcement](https://www.perplexity.ai/hub/blog/introducing-perplexity-deep-research) |
| **Microsoft 365 Copilot Researcher** | Research agent in Microsoft 365 Copilot that combines web results with work data | Commercial | [Docs](https://learn.microsoft.com/en-us/copilot/microsoft-365/researcher-agent) |
| **Grok DeepSearch** | xAI's research mode in Grok, with access to real-time X data | Commercial | [Site](https://grok.com) |
| **Kimi-Researcher** | Moonshot AI's research agent trained end to end with reinforcement learning | Commercial | [Blog](https://moonshotai.github.io/Kimi-Researcher/) |
| **GPT Researcher** | Widely used open-source research agent producing cited reports from web and local sources | Open source (Apache-2.0) | [Site](https://gptr.dev) · [Repo](https://github.com/assafelovic/gpt-researcher) |
| **Tongyi DeepResearch** | Alibaba's open-weight research agent model and framework | Open source (Apache-2.0) | [Site](https://tongyi-agent.github.io) · [Repo](https://github.com/Alibaba-NLP/DeepResearch) |
| **MiroThinker** | Open research agent models optimised for long-horizon search and prediction tasks | Open source (Apache-2.0) | [Repo](https://github.com/MiroMindAI/MiroThinker) |
| **STORM** | Stanford's system for writing Wikipedia-style articles from web research; influential in the research community | Open source (MIT) | [Site](https://storm.genie.stanford.edu) · [Repo](https://github.com/stanford-oval/storm) |
| **deep-research (dzhng)** | Minimal reference implementation of an iterative deep research loop | Open source (MIT) | [Repo](https://github.com/dzhng/deep-research) |
| **Open Deep Research (LangChain)** | Configurable LangGraph research agent across model and search providers ⚠️ archived | Open source (MIT) | [Repo](https://github.com/langchain-ai/open_deep_research) |

## General-purpose and personal agents

Assistants that take broad, open-ended tasks (research, documents, purchases, scheduling, messaging) and run for minutes to hours, either in the cloud or on the user's own machine.

### Hosted assistants

| Name | Description | Type | Links |
|---|---|---|---|
| **ChatGPT Work** | OpenAI's long-running agent in ChatGPT for turning a goal into finished deliverables across connected apps | Commercial | [Site](https://chatgpt.com) |
| **Claude Cowork** | Anthropic's agent in the Claude apps that carries out multi-step tasks on the user's files and connected tools in a sandboxed environment | Commercial | [Site](https://claude.com/product/cowork) |
| **Gemini Agent** | Agent features in the Gemini app that chain actions across Google services and third-party apps | Commercial | [Site](https://gemini.google) |
| **Manus** | General-purpose autonomous agent working in a cloud VM; acquired by Meta at the end of 2025 and still operated as a service | Commercial | [Site](https://manus.im) |
| **Perplexity Computer** | Perplexity's cloud agent that orchestrates multiple models and sub-agents for long tasks, and can drive Comet | Commercial | [Site](https://www.perplexity.ai/computer) |
| **Genspark** | "Super agent" for research, slides, documents and phone calls | Commercial | [Site](https://www.genspark.ai) |
| **Kimi Agent** | Moonshot AI's agent for documents, slides, spreadsheets, websites and research | Commercial | [Site](https://www.kimi.com/agent) |
| **MiniMax Agent** | MiniMax's general-purpose agent for multi-step tasks and app building | Commercial | [Site](https://agent.minimax.io) |
| **Alexa+** | Amazon's generative-AI Alexa, able to take actions with partner services | Commercial | [Announcement](https://www.aboutamazon.com/news/devices/new-alexa-generative-artificial-intelligence) |

### Self-hosted personal agents

Always-on agents that run on the user's own machine or server, are reached through messaging apps (WhatsApp, Telegram, Slack, Discord and others), and have persistent memory, scheduled jobs and broad system access. This category grew rapidly from early 2026. These agents usually hold credentials and can execute commands, so their security model warrants care.

| Name | Description | Type | Links |
|---|---|---|---|
| **OpenClaw** (formerly Clawdbot, Moltbot) | Personal assistant gateway connecting LLMs to chat apps, local tools and skills; moved to an independent foundation sponsored by OpenAI after its creator joined OpenAI in February 2026 | Open source (MIT) | [Site](https://openclaw.ai) · [Docs](https://docs.openclaw.ai) · [Repo](https://github.com/openclaw/openclaw) |
| **Hermes Agent** | Nous Research's self-improving personal agent with persistent memory and skills | Open source (MIT) | [Site](https://hermes-agent.nousresearch.com) · [Repo](https://github.com/NousResearch/hermes-agent) |
| **NanoClaw** | Lightweight OpenClaw alternative that runs agents in containers, built on the Claude Agent SDK | Open source (MIT) | [Repo](https://github.com/nanocoai/nanoclaw) |
| **nanobot** | Ultra-lightweight Python personal agent with web UI, MCP, memory and chat-app integrations | Open source (MIT) | [Repo](https://github.com/HKUDS/nanobot) |
| **IronClaw** | NEAR AI's privacy- and security-focused agent runtime in the OpenClaw style | Open source (Apache-2.0) | [Repo](https://github.com/nearai/ironclaw) |
| **ZeroClaw** | Small, fast personal-assistant infrastructure written in Rust | Open source (Apache-2.0) | [Repo](https://github.com/zeroclaw-labs/zeroclaw) |
| **PicoClaw** | Minimal personal agent designed for low-resource hardware | Open source (MIT) | [Repo](https://github.com/sipeed/picoclaw) |
| **Agent Zero** | Personal agent framework that uses the computer as a tool and grows its own toolset | Open source (MIT) | [Repo](https://github.com/agent0ai/agent-zero) |
| **DeerFlow** | ByteDance's long-horizon "super agent" harness for research, coding and content creation, with sandboxes, memory and sub-agents | Open source (MIT) | [Repo](https://github.com/bytedance/deer-flow) |
| **OpenManus** | Open-source reproduction of the Manus-style general agent | Open source (MIT) | [Repo](https://github.com/FoundationAgents/OpenManus) |
| **OWL** | CAMEL-AI's multi-agent system for real-world task automation | Open source (Apache-2.0) | [Repo](https://github.com/camel-ai/owl) |
| **Khoj** | Self-hostable personal AI for search, research and scheduled automations | Open source (AGPL-3.0) | [Repo](https://github.com/khoj-ai/khoj) |
| **AutoGPT** | One of the first autonomous agents (2023), now a platform for building and running agent workflows; historically important | Source-available (Polyform Shield for platform) | [Repo](https://github.com/Significant-Gravitas/AutoGPT) |

## Enterprise agent platforms

Platforms for building, deploying and governing agents inside organisations, usually tied to the vendor's data and application stack. Most now support [Protocols](Protocols) such as MCP and A2A for interoperability.

| Name | Description | Type | Links |
|---|---|---|---|
| **Microsoft Copilot Studio** | Low-code builder for agents in Microsoft 365 Copilot, Teams and custom channels, integrated with Power Platform | Commercial | [Site](https://www.microsoft.com/en-us/microsoft-copilot/microsoft-copilot-studio) · [Docs](https://learn.microsoft.com/en-us/microsoft-copilot-studio/) |
| **Microsoft Agent 365** | Control plane for registering, securing and governing agents across an organisation | Commercial | [Docs](https://learn.microsoft.com/en-us/microsoft-agent-365/) |
| **Microsoft Foundry Agent Service** | Azure service for building and hosting pro-code agents with enterprise identity and observability | Commercial | [Docs](https://learn.microsoft.com/en-us/azure/foundry/agents/overview) |
| **Salesforce Agentforce** | Agents for sales, service, marketing and commerce built on Salesforce data and workflows | Commercial | [Site](https://www.salesforce.com/agentforce/) |
| **Gemini Enterprise** (formerly Google Agentspace) | Google's workplace agent product ("Gemini for business") spanning email, documents, code, data and business apps | Commercial | [Site](https://cloud.google.com/gemini-enterprise) · [Announcement](https://cloud.google.com/blog/products/ai-machine-learning/introducing-gemini-enterprise) |
| **Gemini Enterprise Agent Platform** (formerly Vertex AI) | Google Cloud's developer platform for building, deploying and managing agents, including Agent Engine | Commercial | [Site](https://cloud.google.com/products/gemini-enterprise-agent-platform) |
| **OpenAI Frontier** | OpenAI's enterprise platform for deploying and governing agents ("AI coworkers") with shared context and permissions, including third-party agents | Commercial | [Site](https://openai.com/business/frontier/) |
| **Amazon Bedrock AgentCore** | AWS services for running agents in production: runtime, memory, identity, gateway, browser, code interpreter and observability | Commercial | [Site](https://aws.amazon.com/bedrock/agentcore/) |
| **Amazon Quick** (Quick Suite) | AWS's workplace agent suite for research, business intelligence and automation | Commercial | [Site](https://aws.amazon.com/quick/) |
| **AWS Transform** | AWS agents for large-scale code and infrastructure migration and modernisation | Commercial | [Site](https://aws.amazon.com/transform/) |
| **ServiceNow AI Agents** | Agents and orchestration for IT, HR and customer workflows on the ServiceNow platform | Commercial | [Site](https://www.servicenow.com/products/ai-agents.html) |
| **IBM watsonx Orchestrate** | Agent builder and orchestrator with prebuilt domain agents and multi-vendor agent management | Commercial | [Site](https://www.ibm.com/products/watsonx-orchestrate) |
| **SAP Joule** | SAP's assistant and agents operating across SAP business applications | Commercial | [Site](https://www.sap.com/products/artificial-intelligence/joule.html) |
| **Oracle AI Agents** | Agents embedded in Oracle Fusion Cloud Applications, with AI Agent Studio for building custom ones | Commercial | [Site](https://www.oracle.com/applications/fusion-ai/) |
| **Workday AI agents** | Agents for HR and finance processes, managed through Workday's agent system of record | Commercial | [Site](https://www.workday.com/en-us/ai-agents.html) |
| **UiPath agentic automation** | Combines LLM agents with UiPath's RPA robots and process orchestration | Commercial | [Site](https://www.uipath.com/platform/agentic-automation) |
| **Atlassian Rovo** | Agents and enterprise search across Jira, Confluence and connected apps | Commercial | [Site](https://www.atlassian.com/software/rovo) |
| **Glean** | Enterprise search platform with agents grounded in company knowledge | Commercial | [Site](https://www.glean.com/ai-agents) |

### Customer-service agents

| Name | Description | Type | Links |
|---|---|---|---|
| **Sierra** | Conversational customer-experience agents for brands, across chat and voice | Commercial | [Site](https://sierra.ai) |
| **Decagon** | AI customer-support agents configured through natural-language procedures | Commercial | [Site](https://decagon.ai) |
| **Zendesk AI agents** | Autonomous support agents within the Zendesk service platform | Commercial | [Site](https://www.zendesk.com/service/ai/) |

For voice-based agents, see [Audio](Audio).

---

**See also:** [Agent](Agent) · [Frameworks](Frameworks) · [Protocols](Protocols) · [Models](Models) · [Evaluation](Evaluation) · [Lists](Lists) · [Glossary](Glossary)

*Last reviewed: October 2026*

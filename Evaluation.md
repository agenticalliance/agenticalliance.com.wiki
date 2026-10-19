# Evaluation, Observability & Safety

Agents are harder to test than single model calls: they take many steps, call tools, change external state and can fail in ways that only appear late in a long trajectory. This page collects the main public benchmarks for agentic capability, the frameworks used to write and run evaluations, the observability tools used to trace agents in production, and the security tooling, standards and regulation that apply to agents as of October 2026. Benchmark scores change quickly and depend heavily on the harness, prompts and compute budget used, so this page describes what each benchmark measures rather than listing scores; see the linked leaderboards for current results. Inclusion is not an endorsement.

## Agent benchmarks

### Software engineering and terminal use

| Name | What it measures | Links |
|---|---|---|
| **SWE-bench Pro** | Long-horizon software-engineering tasks from public and private (commercial) repositories, designed to resist contamination; a public set plus held-out commercial subsets | [Leaderboard](https://scale.com/leaderboard/swe_bench_pro_public) · [Repo](https://github.com/scaleapi/SWE-bench_Pro-os) |
| **SWE-bench / SWE-bench Verified** | Resolving real GitHub issues in Python repositories, checked by the project's own tests; Verified is a human-validated 500-task subset. Widely reported, but OpenAI stopped reporting Verified in February 2026, citing flawed tests and training-data contamination | [Site](https://www.swebench.com/) · [Repo](https://github.com/SWE-bench/SWE-bench) · [OpenAI note](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/) |
| **Terminal-Bench** | Hard, realistic tasks completed in a containerised terminal (compiling, system administration, data work, security); version 2.0 is run with the Harbor harness | [Site](https://www.tbench.ai/) · [Repo](https://github.com/harbor-framework/terminal-bench) |
| **MLE-bench** | Machine-learning engineering: Kaggle competitions solved end-to-end by an agent | [Repo](https://github.com/openai/mle-bench) |
| **LiveCodeBench** | Competitive-programming problems collected after model training cut-offs to limit contamination | [Site](https://livecodebench.github.io/) · [Repo](https://github.com/LiveCodeBench/LiveCodeBench) |
| **Cybench** | Professional capture-the-flag cybersecurity tasks, used in frontier-model safety evaluations | [Site](https://cybench.github.io/) · [Repo](https://github.com/andyzorigin/cybench) |

### Tool use and conversational agents

| Name | What it measures | Links |
|---|---|---|
| **tau-bench / tau2-bench** | Agents serving simulated users under domain policies (retail, airline, telecom) via tools; tau2 adds dual-control settings where the user also acts, and reports pass^k reliability across repeated trials | [tau2 repo](https://github.com/sierra-research/tau2-bench) · [tau-bench repo](https://github.com/sierra-research/tau-bench) |
| **Berkeley Function Calling Leaderboard (BFCL)** | Accuracy of function and tool calls, including multi-turn and multi-step agentic cases | [Site](https://gorilla.cs.berkeley.edu/leaderboard.html) · [Repo](https://github.com/ShishirPatil/gorilla) |
| **MCP-Universe** | Agents completing tasks against real [Model Context Protocol](Protocols) servers (maps, finance, browsers, repositories) | [Repo](https://github.com/SalesforceAIResearch/MCP-Universe) |
| **GAIA** | General-assistant questions that need web browsing, file handling and multi-step reasoning; simple for humans, hard for models | [Dataset](https://huggingface.co/datasets/gaia-benchmark/GAIA) · [Paper](https://arxiv.org/abs/2311.12983) |
| **Meta Agents Research Environments (ARE) / Gaia2** | Platform for building dynamic, asynchronous agent environments, and the Gaia2 benchmark built on it | [Repo](https://github.com/facebookresearch/meta-agents-research-environments) |

### Computer use and the web

| Name | What it measures | Links |
|---|---|---|
| **OSWorld** | Open-ended tasks on real desktop operating systems (Ubuntu, Windows, macOS) through screenshots and keyboard/mouse control; OSWorld-Verified is the maintained version | [Site](https://os-world.github.io/) · [Repo](https://github.com/xlang-ai/OSWorld) |
| **WebArena** | Tasks on self-hosted, realistic websites (shopping, forums, GitLab, maps); WebArena-Verified is a cleaned-up revision | [Site](https://webarena.dev/) · [Repo](https://github.com/web-arena-x/webarena) · [Verified](https://github.com/ServiceNow/webarena-verified) |
| **BrowseComp** | Hard-to-find facts that require persistent, creative web browsing; answers are short and easy to verify | [Paper](https://arxiv.org/abs/2504.12516) · [Code](https://github.com/openai/simple-evals) |
| **BrowserGym** | Unified gym environment wrapping several web-agent benchmarks (WebArena, WorkArena, MiniWoB and others) | [Repo](https://github.com/ServiceNow/BrowserGym) |
| **Windows Agent Arena** | Computer-use tasks across Windows applications, runnable in parallel in the cloud | [Repo](https://github.com/microsoft/WindowsAgentArena) |
| **TheAgentCompany** | Agents acting as employees in a simulated software company, using browsers, code and chat with simulated colleagues | [Site](https://the-agent-company.com/) · [Repo](https://github.com/TheAgentCompany/TheAgentCompany) |

### Long-horizon autonomy and general intelligence

| Name | What it measures | Links |
|---|---|---|
| **METR time horizon** | The length of software and research tasks (measured by how long they take skilled humans) that an agent completes with 50% (or 80%) reliability; tracked across model generations to estimate the growth rate of autonomy | [Site](https://metr.org/) · [Paper](https://arxiv.org/abs/2503.14499) |
| **ARC-AGI** | Fluid intelligence on novel abstract puzzles. ARC-AGI-1 and -2 are static grid puzzles; ARC-AGI-3 (March 2026) is a set of interactive, game-like environments where the agent must discover the rules and goals by itself | [Site](https://arcprize.org/) · [ARC-AGI-3](https://arcprize.org/blog/arc-agi-3-launch) |
| **Humanity's Last Exam (HLE)** | Expert-written, closed-ended questions across many academic fields at the frontier of human knowledge; often reported with and without tool use | [Site](https://lastexam.ai/) · [Repo](https://github.com/centerforaisafety/hle) |
| **GDPval** | Economically valuable work products (documents, spreadsheets, presentations) across many occupations, graded against work by industry professionals | [OpenAI](https://openai.com/index/gdpval/) |
| **Vending-Bench** | Long-running coherence: an agent operates a simulated vending-machine business over many simulated days | [Site](https://andonlabs.com/evals/vending-bench) |

### Aggregators

| Name | Description | Links |
|---|---|---|
| **HAL (Holistic Agent Leaderboard)** | Princeton's cross-benchmark agent leaderboard reporting cost alongside accuracy; its harness is archived ⚠️ and the project now focuses on a reliability dashboard | [Site](https://hal.cs.princeton.edu/) |
| **Epoch AI Benchmarking Hub** | Independently run results on many of the benchmarks above | [Site](https://epoch.ai/benchmarks) |
| **Scale SEAL leaderboards** | Expert-built private benchmarks including SWE-bench Pro and HLE | [Site](https://scale.com/leaderboard) |

See [Models](Models) for general model leaderboards such as LMArena and Artificial Analysis.

## Evaluation frameworks

| Name | Description | Links |
|---|---|---|
| **Inspect** | Open-source evaluation framework from the UK AI Security Institute, with agent, tool-use and sandboxing support; Inspect Evals is a large community collection of ready-made benchmarks | [Docs](https://inspect.aisi.org.uk/) · [Repo](https://github.com/UKGovernmentBEIS/inspect_ai) · [Inspect Evals](https://github.com/UKGovernmentBEIS/inspect_evals) |
| **Harbor** | Framework for running agents against containerised task environments at scale; the official harness for Terminal-Bench 2.0 | [Site](https://harborframework.com/) · [Repo](https://github.com/harbor-framework/harbor) |
| **promptfoo** | Command-line tool and library for prompt, model and agent testing and for LLM red-teaming, configured in YAML | [Site](https://www.promptfoo.dev/) · [Repo](https://github.com/promptfoo/promptfoo) |
| **DeepEval** | Pytest-style unit testing for LLM apps and agents, with metrics for tool correctness, task completion and RAG | [Docs](https://deepeval.com/) · [Repo](https://github.com/confident-ai/deepeval) |
| **OpenAI Evals** | OpenAI's open-source framework and registry of evaluations; hosted evals are also available in the OpenAI platform | [Repo](https://github.com/openai/evals) |
| **Braintrust** | Hosted evaluation and observability platform with datasets, scorers and experiment comparison; `autoevals` is its open-source scorer library | [Site](https://www.braintrust.dev/) · [autoevals](https://github.com/braintrustdata/autoevals) |
| **OpenEvals / AgentEvals** | LangChain's open-source evaluators, including LLM-as-judge and agent-trajectory evaluators | [Repo](https://github.com/langchain-ai/openevals) |
| **Ragas** | Metrics and test-set generation for retrieval-augmented generation and agent workflows | [Docs](https://docs.ragas.io/) · [Repo](https://github.com/vibrantlabsai/ragas) |
| **LM Evaluation Harness** | EleutherAI's standard harness for academic model benchmarks | [Repo](https://github.com/EleutherAI/lm-evaluation-harness) |
| **HELM** | Stanford CRFM's holistic evaluation framework and leaderboards | [Site](https://crfm.stanford.edu/helm/) · [Repo](https://github.com/stanford-crfm/helm) |
| **ControlArena** | Library from the UK AI Security Institute for AI-control experiments: testing whether monitoring and protocols catch a misbehaving agent | [Repo](https://github.com/UKGovernmentBEIS/control-arena) |

## Observability and tracing

Tracing records each model call, tool call and intermediate step of an agent run so failures can be debugged and turned into evaluation cases.

| Name | Description | Links |
|---|---|---|
| **OpenTelemetry GenAI semantic conventions** | Vendor-neutral standard attribute names and span structure for model calls, agents and tool executions; increasingly emitted natively by frameworks and supported by the tools below | [Spec](https://opentelemetry.io/docs/specs/semconv/gen-ai/) · [Repo](https://github.com/open-telemetry/semantic-conventions) |
| **Langfuse** | Open-source (MIT) LLM engineering platform: tracing, prompt management, evaluations and datasets; self-hostable | [Site](https://langfuse.com/) · [Repo](https://github.com/langfuse/langfuse) |
| **LangSmith** | LangChain's hosted tracing, evaluation and monitoring platform; works with or without LangChain | [Docs](https://docs.langchain.com/langsmith) · [Python SDK](https://github.com/langchain-ai/langsmith-python) |
| **Arize Phoenix** | Open-source tracing and evaluation built on OpenTelemetry and OpenInference | [Docs](https://arize.com/docs/phoenix) · [Repo](https://github.com/Arize-ai/phoenix) |
| **OpenLLMetry** | OpenTelemetry instrumentation libraries for LLM providers, vector databases and frameworks, from Traceloop | [Repo](https://github.com/traceloop/openllmetry) |
| **Helicone** | Open-source proxy-based observability: logging, cost tracking and caching | [Site](https://www.helicone.ai/) · [Repo](https://github.com/Helicone/helicone) |
| **Opik** | Open-source tracing, evaluation and monitoring from Comet | [Repo](https://github.com/comet-ml/opik) |
| **Weave** | Weights & Biases' toolkit for tracing and evaluating LLM applications | [Docs](https://weave-docs.wandb.ai/) · [Repo](https://github.com/wandb/weave) |
| **MLflow** | Open-source ML platform with OpenTelemetry-compatible GenAI tracing and evaluation | [Docs](https://mlflow.org/docs/latest/genai/) · [Repo](https://github.com/mlflow/mlflow) |
| **Pydantic Logfire** | OpenTelemetry-based observability platform with first-class Pydantic AI support | [Site](https://pydantic.dev/logfire) · [SDK repo](https://github.com/pydantic/logfire) |
| **OpenLIT** | Open-source, OpenTelemetry-native observability for LLMs and GPUs | [Repo](https://github.com/openlit/openlit) |
| **AgentOps** | SDK for session replay, cost and error tracking across agent frameworks | [Repo](https://github.com/AgentOps-AI/agentops) |
| **Agenta** | Open-source platform for prompt management, evaluation and observability | [Repo](https://github.com/Agenta-AI/agenta) |

## Safety and security

### Threat models and guidance

| Name | Description | Links |
|---|---|---|
| **OWASP Top 10 for Agentic Applications** | Peer-reviewed list of the main risks specific to autonomous agents (ASI01–ASI10), covering goal hijacking, tool misuse, identity and privilege abuse, supply chain, unexpected code execution, memory poisoning, inter-agent communication, cascading failures, human–agent trust and rogue agents; first edition published December 2025 | [OWASP](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) |
| **OWASP Top 10 for LLM Applications** | The baseline list of LLM application risks, led by prompt injection, sensitive-information disclosure and excessive agency | [OWASP](https://genai.owasp.org/llm-top-10/) |
| **MCP server supply chain** | MCP servers launched with `npx …@latest` update silently inside coding assistants. The independent [Shopify Dev MCP changelog](https://github.com/frmoretto/shopify-dev-mcp-changelog) documents unannounced breaking changes, growing telemetry and context size in one widely used server; pin versions and review diffs before upgrading | [Example](https://frmoretto.github.io/shopify-dev-mcp-changelog/) |
| **MITRE ATLAS** | Knowledge base of adversary tactics and techniques against AI systems, modelled on ATT&CK | [Site](https://atlas.mitre.org/) |
| **Simon Willison: the "lethal trifecta"** | Widely cited framing: an agent with access to private data, exposure to untrusted content and a way to communicate externally can be made to exfiltrate data | [Post](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) |
| **Design patterns for securing LLM agents against prompt injection** | Paper describing architectural patterns (plan-then-execute, dual LLM, action selector and others) that constrain what injected text can cause | [Paper](https://arxiv.org/abs/2506.08837) |
| **CaMeL** | Google DeepMind's design that separates trusted control flow from untrusted data with capability tracking, defeating prompt injection by construction rather than detection | [Paper](https://arxiv.org/abs/2503.18813) |

### Prompt-injection testing and red-teaming

| Name | Description | Links |
|---|---|---|
| **AgentDojo** | Benchmark environment of agent tasks with embedded prompt-injection attacks, for measuring both utility and attack success | [Site](https://agentdojo.spylab.ai/) · [Repo](https://github.com/ethz-spylab/agentdojo) |
| **garak** | NVIDIA's LLM vulnerability scanner, probing for prompt injection, jailbreaks, data leakage and more | [Repo](https://github.com/NVIDIA/garak) |
| **PyRIT** | Microsoft's Python Risk Identification Tool for automated red-teaming of generative AI systems | [Repo](https://github.com/microsoft/PyRIT) |
| **promptfoo red teaming** | Automated adversarial testing for agents and RAG pipelines (see Evaluation frameworks above) | [Docs](https://www.promptfoo.dev/docs/red-team/) |

### Guardrail libraries and classifiers

| Name | Description | Links |
|---|---|---|
| **NeMo Guardrails** | NVIDIA's toolkit for programmable input, output, dialogue and tool-call rails | [Docs](https://docs.nvidia.com/nemo/guardrails/) · [Repo](https://github.com/NVIDIA-NeMo/Guardrails) |
| **Guardrails AI** | Python framework and validator hub for checking and correcting model inputs and outputs | [Site](https://www.guardrailsai.com/) · [Repo](https://github.com/guardrails-ai/guardrails) |
| **Llama Guard / Prompt Guard (PurpleLlama)** | Meta's open safety classifiers for content moderation and prompt-injection/jailbreak detection, plus LlamaFirewall for agents | [Repo](https://github.com/meta-llama/PurpleLlama) |
| **gpt-oss-safeguard** | OpenAI's open-weight reasoning models that classify content against a developer-written policy | [Hugging Face](https://huggingface.co/openai/gpt-oss-safeguard-120b) |
| **Presidio** | Detection and redaction of personally identifiable information in text, images and structured data | [Repo](https://github.com/data-privacy-stack/presidio) |

| **Hardstop** | Pre-execution check for coding agents: validates every shell command and file read against a published set of detection patterns, blocking destructive commands and credential access, and fails closed when uncertain. CC BY 4.0 | [Repo](https://github.com/frmoretto/hardstop) · [Patterns](https://github.com/frmoretto/hardstop-patterns) |

⚠️ Protect AI's LLM Guard was archived in 2026.

### Sandboxes for agent code execution

Running agent-written code and shell commands in isolation limits the damage from mistakes and from prompt injection.

| Name | Description | Links |
|---|---|---|
| **E2B** | Open-source cloud sandboxes (Firecracker microVMs) for running AI-generated code, with Python and JavaScript SDKs | [Site](https://e2b.dev/) · [Repo](https://github.com/e2b-dev/E2B) |
| **Daytona** | Hosted sandbox infrastructure for running AI-generated code; the open-source repository was archived in 2026 ⚠️ while the service continues | [Site](https://www.daytona.io/) |
| **Modal Sandboxes** | Serverless containers that can be created on demand to run untrusted code | [Docs](https://modal.com/docs/guide/sandboxes) |
| **Agent Sandbox (Kubernetes SIG)** | Kubernetes custom resource for isolated, stateful sandboxes for agent workloads | [Repo](https://github.com/kubernetes-sigs/agent-sandbox) |
| **Anthropic Sandbox Runtime** | Lightweight OS-level sandboxing (filesystem and network restrictions) for local agent processes, used by Claude Code | [Repo](https://github.com/anthropics/sandbox-runtime) |
| **gVisor** | Application kernel providing container isolation, used by several sandbox services | [Site](https://gvisor.dev/) · [Repo](https://github.com/google/gvisor) |
| **Firecracker** | Lightweight microVM monitor underlying many agent sandboxes | [Site](https://firecracker-microvm.github.io/) · [Repo](https://github.com/firecracker-microvm/firecracker) |

### Standards, regulation and public bodies

| Name | Description | Links |
|---|---|---|
| **NIST AI Risk Management Framework** | Voluntary US framework (Govern, Map, Measure, Manage) for AI risk, with a Generative AI Profile (NIST AI 600-1, 2024) | [NIST](https://www.nist.gov/itl/ai-risk-management-framework) |
| **NIST AI Agent Standards Initiative** | Launched February 2026 by NIST's Center for AI Standards and Innovation (CAISI, the former US AI Safety Institute, renamed June 2025) to develop standards and research on agent security, identity and interoperability. As of October 2026 NIST's site names the centre the Center for Advancing Innovation and Standards for Super Intelligence (CAISSI) | [Announcement](https://www.nist.gov/news-events/news/2026/02/announcing-ai-agent-standards-initiative-interoperable-and-secure) · [Centre](https://www.nist.gov/caisi) |
| **EU AI Act** | Prohibited practices and AI-literacy duties have applied since 2 February 2025, and general-purpose AI (GPAI) model obligations since 2 August 2025, with Commission enforcement powers from 2 August 2026. Article 50 transparency duties (telling people they are dealing with an AI system and marking synthetic content) apply from 2 August 2026, with a grace period to 2 December 2026 for marking content from systems already on the market. The 2026 AI Omnibus amendment moved high-risk obligations to 2 December 2027 (Annex III use cases) and 2 August 2028 (Annex I regulated products) | [EU AI Act](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai) · [Timeline](https://artificialintelligenceact.eu/implementation-timeline/) |
| **ISO/IEC 42001** | International management-system standard for organisations developing or using AI | [ISO](https://www.iso.org/standard/42001) |
| **UK AI Security Institute (AISI)** | UK government body (renamed from AI Safety Institute in 2025) that evaluates frontier models and maintains Inspect and ControlArena | [Site](https://www.aisi.gov.uk/) |
| **Frontier safety frameworks** | Developer policies setting capability thresholds and safeguards: Anthropic's Responsible Scaling Policy, OpenAI's Preparedness Framework and Google DeepMind's Frontier Safety Framework | [Anthropic](https://www.anthropic.com/responsible-scaling-policy) · [OpenAI](https://openai.com/index/updating-our-preparedness-framework/) · [Google DeepMind](https://deepmind.google/blog/strengthening-our-frontier-safety-framework/) |

---

**See also:** [Models](Models) · [Agent Applications](Applications) · [Frameworks](Frameworks) · [Protocols](Protocols) · [Agent](Agent) · [Glossary](Glossary)

*Last reviewed: October 2026*

# Models for Agents

Large language models are the reasoning core of most AI agents: they plan, choose tools, read results and decide when a task is finished. This page describes the model families most used for agentic work as of October 2026, split into proprietary (API-only) frontier families and open-weight families, followed by the software used to run open models locally, the gateways used to route between providers, and the leaderboards used to compare them. Families are described rather than every point release; a current flagship is named only where the vendor's own documentation or model listing confirms it. Release cadences are fast, so check each vendor's model page before relying on a specific version. Inclusion is not an endorsement.

## Proprietary frontier families

Models available through vendor APIs and cloud platforms; weights are not released.

| Family | Developer | Access | Notes for agentic use | Links |
|---|---|---|---|---|
| **Claude** | Anthropic | API; also on Amazon Bedrock, Google Cloud Vertex AI and Microsoft Foundry | Tiered lineup: Fable (demanding reasoning and long-horizon agentic work), Opus (long-running agentic coding and knowledge work), Sonnet (speed/intelligence balance) and Haiku (high-volume, latency-sensitive). Current generation per vendor docs: Fable 5.1, Opus 5.5, Sonnet 5.5, Haiku 5.5, all with 1M-token context and adaptive thinking controlled by an effort parameter. Server-side web search and code-execution tools; powers [Claude Code](Applications) | [Models](https://platform.claude.com/docs/en/about-claude/models/overview) · [Docs](https://platform.claude.com/docs/) |
| **GPT** | OpenAI | API; also on Microsoft Foundry | The separate o-series reasoning line has been folded into the main GPT line, with configurable reasoning effort. Current flagships per vendor docs: GPT-6 Astra (most capable), GPT-6.1 Sol (lower cost) and GPT-6 Luna (high volume). Responses API with built-in tools (web search, file search, code interpreter, computer use); powers Codex | [Models](https://developers.openai.com/api/docs/models) · [Docs](https://developers.openai.com/api/docs) |
| **Gemini** | Google DeepMind | Gemini API (Google AI Studio) and Vertex AI | Natively multimodal (text, image, audio, video) with long context. Current flagship per vendor docs: Gemini 4 Argon, a reasoning model with a 1M-token context window; Flash and Flash-Lite tiers for lower latency and cost; separate Live models for real-time voice. Grounding with Google Search, code execution and computer-use tooling | [Models](https://ai.google.dev/gemini-api/docs/models) · [Docs](https://ai.google.dev/gemini-api/docs) |
| **Grok** | xAI | API; also via some cloud marketplaces | Reasoning and non-reasoning variants, plus a multi-agent variant. Current flagship per vendor docs: Grok 4.7, recommended for code and chat. Server-side search tools including X (Twitter) search | [Models](https://docs.x.ai/docs/models) · [Docs](https://docs.x.ai/) |
| **Mistral (premier)** | Mistral AI | API (La Plateforme), Le Chat, cloud marketplaces | Mistral Medium 3.5 is described by the vendor as a frontier-class multimodal model optimised for agentic and coding use; also offers Codestral for code completion. Mistral's open-weight models are listed below | [Models](https://docs.mistral.ai/getting-started/models/models_overview/) · [Docs](https://docs.mistral.ai/) |
| **Command** | Cohere | API; private and on-premises deployment | Enterprise-oriented models for tool use, RAG and multilingual work. Command A+ is the vendor's latest Command model and its first mixture-of-experts model. Paired with Cohere's Embed and Rerank models for retrieval | [Models](https://docs.cohere.com/docs/models) · [Docs](https://docs.cohere.com/) |
| **Amazon Nova** | Amazon | Amazon Bedrock | Second-generation Nova 2 family (Lite, Pro, Omni, Sonic for speech) announced December 2025. Nova Act is a companion service for building browser-automation agents | [Docs](https://docs.aws.amazon.com/nova/) · [Nova Act](https://nova.amazon.com/act) |

## Open-weight families

Models whose weights can be downloaded and run on your own hardware or by third-party inference providers. "Open weights" is not the same as open source: training data and code are usually not released, and licences vary. Check the licence on each model card before commercial use.

| Family | Developer | Access (licence) | Notes for agentic use | Links |
|---|---|---|---|---|
| **Qwen** | Alibaba (Qwen team) | Open weights; most models Apache 2.0, largest model under a custom Qwen licence. Proprietary Max/Plus tiers via Alibaba Cloud Model Studio | Broadest open family: dense and mixture-of-experts (MoE) models from small to very large, vision-language, coder and embedding variants. The Qwen3.8 generation (2026) spans sizes up to a 2.4T-parameter MoE; Qwen3-Coder-Next targets agentic coding. Widely used as a base for fine-tunes | [Hugging Face](https://huggingface.co/Qwen) · [GitHub](https://github.com/QwenLM) · [Docs](https://qwen.readthedocs.io/) |
| **DeepSeek** | DeepSeek | Open weights (MIT); also first-party API | Large MoE models with strong reasoning and coding. The V4 generation (2026) comes in Pro and Flash variants; the API serves V4 Pro and V4.1 Flash. DeepSeek also offers search/fetch APIs and an agent harness preview | [Hugging Face](https://huggingface.co/deepseek-ai) · [API docs](https://api-docs.deepseek.com/) · [GitHub](https://github.com/deepseek-ai) |
| **Kimi** | Moonshot AI | Open weights (Kimi licence: MIT-style permissions with added conditions; see model card); also first-party API | Very large MoE models trained for long-horizon tool use and agentic coding. Kimi K3 (June 2026) is the latest release; Kimi K2.x models remain widely deployed | [Hugging Face](https://huggingface.co/moonshotai) · [GitHub](https://github.com/MoonshotAI) · [Platform](https://platform.moonshot.ai/) |
| **GLM** | Z.ai (Zhipu AI) | Open weights (GLM licence: MIT-style, with a security-review condition for very large model-as-a-service operators; earlier GLM-4.5 models MIT); also first-party API | Agent-oriented MoE models with "thinking" modes, used heavily with coding agents. GLM-5.3 (August 2026) in full and Flash sizes; also served on third-party platforms including Mistral's | [Hugging Face](https://huggingface.co/zai-org) · [GitHub](https://github.com/zai-org) · [Docs](https://docs.z.ai/) |
| **MiniMax** | MiniMax | Open weights (MiniMax community licence); also first-party API | Efficient MoE models positioned for coding and agent workflows with long context. MiniMax-M3 (June 2026) is the latest text/vision model | [Hugging Face](https://huggingface.co/MiniMaxAI) · [GitHub](https://github.com/MiniMax-AI) · [Platform](https://platform.minimax.io/) |
| **gpt-oss** | OpenAI | Open weights (Apache 2.0) | OpenAI's open-weight reasoning models, gpt-oss-120b and gpt-oss-20b (August 2025), with configurable reasoning effort, native tool use and the "harmony" response format; gpt-oss-safeguard variants are policy-following safety classifiers | [GitHub](https://github.com/openai/gpt-oss) · [Hugging Face](https://huggingface.co/openai) |
| **Gemma** | Google DeepMind | Open weights (Gemma 4 under Apache 2.0; earlier generations under the Gemma terms of use) | Small and mid-sized models built from Gemini research, suited to local and on-device agents. Gemma 4 (2026) includes dense and MoE sizes with vision input; FunctionGemma is a small model specialised for function calling | [Site](https://deepmind.google/models/gemma/) · [Hugging Face](https://huggingface.co/google) · [GitHub](https://github.com/google-deepmind/gemma) |
| **Mistral (open)** | Mistral AI | Open weights; mostly Apache 2.0 | Mistral Large 3 and Small 4 (Apache 2.0), Mistral Large 4 (open weights), Ministral 3 for edge use, Devstral for coding agents, and Shieldstral as a safety classifier | [Hugging Face](https://huggingface.co/mistralai) · [Models](https://docs.mistral.ai/getting-started/models/models_overview/) |
| **Llama / Muse** | Meta | Open weights (Llama 4 Community Licence; Muse Model Licence with commercial-use limits) | Llama 4 Scout and Maverick (April 2025) were the last Llama releases and remain common in fine-tunes and enterprise deployments. Meta's newer Muse line was first offered only through Meta's app and API; Muse Spark Open, a large MoE model released with open weights in October 2026, is described by Meta as built for coding and agentic work | [Llama](https://www.llama.com/) · [Llama on HF](https://huggingface.co/meta-llama) · [Muse on HF](https://huggingface.co/meta-models) |
| **Nemotron** | NVIDIA | Open weights (Nemotron 3.5 under OpenMDW 1.1; earlier models under the NVIDIA Open Model Licence); many with open training data | Models and post-training datasets aimed at agentic reasoning, plus embedding, reranking, parsing and content-safety models. The Nemotron 3.5 generation includes Lightning, Bolt and Super sizes | [Site](https://developer.nvidia.com/nemotron) · [Hugging Face](https://huggingface.co/nvidia) · [GitHub](https://github.com/NVIDIA-NeMo/Nemotron) |
| **MiMo** | Xiaomi | Open weights (MIT) | Reasoning-focused MoE models; MiMo-V2.6 (September 2026) in Pro and Flash sizes | [Hugging Face](https://huggingface.co/XiaomiMiMo) · [GitHub](https://github.com/XiaomiMiMo) |
| **Step** | StepFun | Open weights (custom licence) | Step-3.x Flash models and Step-5-Preview (September 2026), aimed at agentic and multimodal tasks | [Hugging Face](https://huggingface.co/stepfun-ai) · [GitHub](https://github.com/stepfun-ai) |
| **Granite** | IBM | Open weights (Apache 2.0) | Enterprise-focused small and mid-sized models with tool calling and RAG support; Granite 4.x uses a hybrid Mamba/transformer architecture for efficient long context | [Docs](https://www.ibm.com/granite/docs/) · [Hugging Face](https://huggingface.co/ibm-granite) |
| **OLMo** | Allen Institute for AI (Ai2) | Open weights, data and training code (Apache 2.0) | Fully open models (weights, training data, code and checkpoints), useful for research into how agentic behaviour is learned | [Site](https://allenai.org/olmo) · [Hugging Face](https://huggingface.co/allenai) · [GitHub](https://github.com/allenai/OLMo-core) |
| **LFM** | Liquid AI | Open weights (LFM Open Licence) | Small, efficient hybrid-architecture models designed for on-device and edge agents | [Site](https://www.liquid.ai/) · [Hugging Face](https://huggingface.co/LiquidAI) |

## Local inference and serving

Software for running open-weight models on a laptop, workstation or server. Most expose an OpenAI-compatible API, so agent frameworks can switch between local and hosted models.

| Name | Description | Links |
|---|---|---|
| **llama.cpp** | C/C++ inference engine and the GGUF quantised model format; runs on CPU, Apple Silicon and most GPUs. Includes `llama-server` with an OpenAI-compatible API and tool-calling support | [Repo](https://github.com/ggml-org/llama.cpp) |
| **Ollama** | Desktop and command-line tool that downloads and runs models with one command; local REST and OpenAI-compatible API, with tool calling | [Site](https://ollama.com/) · [Repo](https://github.com/ollama/ollama) |
| **vLLM** | High-throughput serving engine (PagedAttention, continuous batching) and the de facto standard for self-hosting open models in production | [Docs](https://docs.vllm.ai/) · [Repo](https://github.com/vllm-project/vllm) |
| **SGLang** | Serving framework with RadixAttention prefix caching and structured-output support, well suited to multi-turn agent workloads | [Docs](https://docs.sglang.ai/) · [Repo](https://github.com/sgl-project/sglang) |
| **LM Studio** | Desktop application for discovering, running and serving local models (GGUF and MLX), with a local API server and the `lms` command-line tool | [Site](https://lmstudio.ai/) · [CLI repo](https://github.com/lmstudio-ai/lms) |
| **MLX / MLX LM** | Apple's array framework for Apple Silicon and its LLM package for running and fine-tuning models on Macs | [MLX](https://github.com/ml-explore/mlx) · [MLX LM](https://github.com/ml-explore/mlx-lm) |
| **TensorRT-LLM** | NVIDIA's optimised inference library for NVIDIA GPUs | [Docs](https://nvidia.github.io/TensorRT-LLM/) · [Repo](https://github.com/NVIDIA/TensorRT-LLM) |
| **NVIDIA Dynamo** | Datacentre-scale distributed inference framework (disaggregated prefill/decode) that runs on top of engines such as vLLM, SGLang and TensorRT-LLM | [Repo](https://github.com/ai-dynamo/dynamo) |
| **llm-d** | Kubernetes-native distributed inference stack built around vLLM | [Site](https://llm-d.ai/) · [Repo](https://github.com/llm-d/llm-d) |
| **KTransformers** | Framework for running very large MoE models on limited GPU memory using CPU/GPU hybrid inference | [Repo](https://github.com/kvcache-ai/ktransformers) |
| **ExLlamaV3** | Fast quantised inference for consumer NVIDIA GPUs | [Repo](https://github.com/turboderp-org/exllamav3) |
| **LocalAI** | Self-hosted, OpenAI-compatible API server that wraps several back ends | [Site](https://localai.io/) · [Repo](https://github.com/mudler/LocalAI) |
| **Jan** | Open-source desktop chat application that runs models locally | [Site](https://jan.ai/) · [Repo](https://github.com/janhq/jan) |
| **exo** | Runs one model across several consumer devices (for example multiple Macs) as a cluster | [Repo](https://github.com/exo-explore/exo) |
| **llamafile** | Packages a model and runtime into a single executable file | [Repo](https://github.com/mozilla-ai/llamafile) |
| **Hugging Face Transformers** | Reference Python library for model definitions; many engines above build on its model implementations | [Docs](https://huggingface.co/docs/transformers) · [Repo](https://github.com/huggingface/transformers) |

⚠️ Hugging Face Text Generation Inference (TGI) is archived (2026); its README recommends vLLM, SGLang, llama.cpp or MLX instead.

## Model routers and gateways

A gateway sits between an agent and model providers, giving one API across many models with fallbacks, cost tracking, rate limiting and logging.

| Name | Description | Links |
|---|---|---|
| **OpenRouter** | Hosted marketplace and unified OpenAI-compatible API for hundreds of proprietary and open models across many providers, with provider routing and fallbacks | [Site](https://openrouter.ai/) · [Docs](https://openrouter.ai/docs) |
| **LiteLLM** | Open-source Python SDK and proxy server exposing many providers through the OpenAI format, with budgets, keys and logging | [Docs](https://docs.litellm.ai/) · [Repo](https://github.com/BerriAI/litellm) |
| **Vercel AI Gateway** | Hosted gateway integrated with the AI SDK, with provider failover and spend tracking | [Docs](https://vercel.com/docs/ai-gateway) |
| **Cloudflare AI Gateway** | Hosted proxy adding caching, rate limiting, analytics and fallbacks in front of model providers | [Docs](https://developers.cloudflare.com/ai-gateway/) |
| **Portkey Gateway** | Open-source gateway with routing, retries, guardrails and observability; also a hosted service | [Site](https://portkey.ai/) · [Repo](https://github.com/Portkey-AI/gateway) |
| **Bifrost** | Open-source, high-performance gateway written in Go | [Repo](https://github.com/maximhq/bifrost) |
| **Hugging Face Inference Providers** | One API to open-weight models hosted by multiple inference providers | [Docs](https://huggingface.co/docs/inference-providers) |
| **vLLM Semantic Router** | Open-source router that selects a model per request based on the request's content | [Repo](https://github.com/vllm-project/semantic-router) |
| **Cloud model catalogues** | Amazon Bedrock, Google Cloud Vertex AI Model Garden and Microsoft Foundry each host both proprietary and open-weight models under one cloud account | [Bedrock](https://aws.amazon.com/bedrock/) · [Vertex AI](https://cloud.google.com/vertex-ai) · [Foundry](https://ai.azure.com/) |

Specialised inference providers for open-weight models include [Together AI](https://www.together.ai/), [Fireworks AI](https://fireworks.ai/), [Groq](https://groq.com/), [Cerebras](https://www.cerebras.ai/), [DeepInfra](https://deepinfra.com/) and [Baseten](https://www.baseten.co/). The same open model can behave differently across providers because of quantisation and chat-template differences, which matters for tool calling.

## Comparison and leaderboard resources

| Name | Description | Links |
|---|---|---|
| **LMArena** | Crowdsourced pairwise human-preference rankings (formerly Chatbot Arena), with separate text, web-development, vision and other arenas | [Site](https://lmarena.ai/) |
| **Artificial Analysis** | Independent benchmarks of intelligence, speed, latency and price across models and API providers | [Site](https://artificialanalysis.ai/) |
| **Epoch AI Benchmarking Hub** | Independently run benchmark results and data on trends in model capabilities and compute | [Site](https://epoch.ai/benchmarks) |
| **Vals AI** | Independent evaluations on industry-specific tasks (legal, finance, coding) and agent benchmarks | [Site](https://www.vals.ai/) |
| **Scale SEAL leaderboards** | Expert-built private benchmarks, including SWE-bench Pro and Humanity's Last Exam | [Site](https://scale.com/leaderboard) |
| **LiveBench** | Regularly refreshed questions designed to limit training-data contamination | [Site](https://livebench.ai/) · [Repo](https://github.com/LiveBench/LiveBench) |
| **Berkeley Function Calling Leaderboard (BFCL)** | Measures function- and tool-calling accuracy, including multi-turn and agentic scenarios | [Site](https://gorilla.cs.berkeley.edu/leaderboard.html) · [Repo](https://github.com/ShishirPatil/gorilla) |
| **Aider leaderboards** | Code-editing benchmarks (polyglot) measured through the Aider coding assistant | [Site](https://aider.chat/docs/leaderboards/) |
| **OpenRouter Rankings** | Real-world usage share of models by token volume on OpenRouter | [Site](https://openrouter.ai/rankings) |

Agent-specific benchmarks such as SWE-bench, Terminal-Bench, tau-bench and OSWorld are described on the [Evaluation](Evaluation) page. Vendor-reported scores often use different harnesses, prompts and effort settings, so compare results only where the setup is the same.

---

**See also:** [Evaluation](Evaluation) · [Frameworks](Frameworks) · [Agent Applications](Applications) · [Protocols](Protocols) · [Audio](Audio) · [Glossary](Glossary)

*Last reviewed: October 2026*

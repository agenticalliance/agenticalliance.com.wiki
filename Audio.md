# Audio & Voice

Open models, hosted APIs and tools for speech recognition, speech synthesis, real-time voice agents and audio generation. Voice is now a first-class interface for [agents](Agent): most production systems either chain speech-to-text, a text LLM and text-to-speech in a streaming pipeline, or use a single speech-to-speech model through a realtime API. This page covers both approaches, the frameworks that orchestrate them, and the component models. For text LLMs see [Models](Models); for general agent orchestration see [Frameworks](Frameworks).

> ⚠️ = archived or no longer maintained upstream; a successor is listed where one exists. Entries marked *stale* have had no repository activity for 18 months or more but are kept for historical importance.

**Contents:** [Voice agent frameworks & realtime](#voice-agent-frameworks--realtime) · [Speech-to-text](#speech-to-text-asr) · [Text-to-speech](#text-to-speech-tts) · [Voice assistants & applications](#voice-assistants--applications) · [Audio processing](#audio-processing) · [Music & audio generation](#music--audio-generation) · [Benchmarks & guides](#benchmarks--guides)

---

## Voice agent frameworks & realtime

### Open-source orchestration frameworks

Frameworks that handle audio transport (WebRTC, WebSocket, telephony), voice activity detection, turn-taking, interruptions ("barge-in"), and streaming between STT, LLM and TTS services or a speech-to-speech model.

| Name | Description | Links |
|---|---|---|
| Pipecat | Python framework for real-time voice and multimodal agents built as pipelines of frame processors; plugins for most STT, LLM, TTS and realtime APIs. Pipecat Flows (structured conversation state machines) is now part of the core package | [Repo](https://github.com/pipecat-ai/pipecat) · [Docs](https://docs.pipecat.ai/) · [Web client](https://github.com/pipecat-ai/pipecat-client-web) |
| LiveKit Agents | Framework for real-time voice, video and telephony agents running on the LiveKit WebRTC media server; Python and Node.js SDKs, built-in turn detection | [Repo](https://github.com/livekit/agents) · [Node.js](https://github.com/livekit/agents-js) · [Docs](https://docs.livekit.io/agents/) · [Server](https://github.com/livekit/livekit) |
| TEN Framework | Agora-backed framework for real-time conversational voice agents, with a graph-based extension model and companion VAD and turn-detection models (formerly TEN Agent) | [Repo](https://github.com/TEN-framework/ten-framework) |
| OpenAI Agents SDK (voice) | OpenAI's agent SDK includes realtime agents over the Realtime API and chained STT → agent → TTS voice pipelines | [Python](https://github.com/openai/openai-agents-python) · [JS/TS](https://github.com/openai/openai-agents-js) · [Realtime agents demo](https://github.com/openai/openai-realtime-agents) |
| Unmute | Kyutai's system that wraps any text LLM with streaming Kyutai STT (with semantic turn detection) and Kyutai TTS | [Repo](https://github.com/kyutai-labs/unmute) · [Project page](https://kyutai.org/unmute/) |
| FastRTC | Gradio's Python library for turning any function into a real-time audio/video stream over WebRTC or WebSocket, with built-in pause detection | [Repo](https://github.com/gradio-app/fastrtc) |
| Speech-to-Speech | Hugging Face's modular VAD → STT → LLM → TTS pipeline with swappable open models | [Repo](https://github.com/huggingface/speech-to-speech) |
| Bolna | Open-source framework and platform for telephony voice agents | [Repo](https://github.com/bolna-ai/bolna) |
| Dograh | Self-hostable voice agent platform with a visual workflow builder and telephony support; positioned as an open alternative to hosted platforms | [Repo](https://github.com/dograh-hq/dograh) |
| RealtimeVoiceChat | Reference low-latency local voice chat built on RealtimeSTT and RealtimeTTS | [Repo](https://github.com/KoljaB/RealtimeVoiceChat) |
| Vocode | Early open-source library for voice agents over phone and web (*stale*: no activity since late 2024) | [Repo](https://github.com/vocodedev/vocode-core) |

### Realtime speech-to-speech APIs (hosted)

| Name | Description | Links |
|---|---|---|
| OpenAI Realtime API | Low-latency speech-to-speech over WebRTC, WebSocket or SIP with tool calling; `gpt-realtime` model family, plus realtime transcription and translation models | [Docs](https://developers.openai.com/api/docs/guides/realtime) · [Console demo](https://github.com/openai/openai-realtime-console) |
| Gemini Live API | Google's bidirectional streaming API for native-audio Gemini models, with tool use, affective dialogue and video input | [Docs](https://ai.google.dev/gemini-api/docs/live-api) · [Web console](https://github.com/google-gemini/live-api-web-console) |
| Amazon Nova Sonic | Speech-to-speech models on Amazon Bedrock via a bidirectional streaming API, with tool calling | [Docs](https://docs.aws.amazon.com/nova/latest/nova2-userguide/using-conversational-speech.html) |
| Azure Voice Live API | Managed speech-to-speech service on Azure AI Foundry combining Azure Speech with a choice of realtime or text models | [Docs](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/voice-live) |
| xAI Grok Voice | Realtime speech-to-speech API for Grok models with tool use, alongside xAI TTS and STT endpoints | [Docs](https://docs.x.ai/developers/model-capabilities/audio/voice) |
| Ultravox Realtime | Hosted service for Fixie's Ultravox speech-native models, with telephony integrations | [Site](https://www.ultravox.ai/) |
| Hume EVI | Empathic Voice Interface: speech-to-speech API that measures and responds to vocal expression | [Docs](https://dev.hume.ai/voice/docs/speech-to-speech-evi/overview) |
| Deepgram Voice Agent API | Single API combining Deepgram STT, a choice of LLM and Deepgram Aura TTS | [Docs](https://developers.deepgram.com/docs/voice-agent) |

### Hosted voice agent platforms

Commercial platforms that bundle orchestration, telephony, evaluation and analytics, mostly for phone-based agents.

| Name | Description | Links |
|---|---|---|
| Vapi | Developer platform for phone and web voice agents with bring-your-own model providers | [Site](https://vapi.ai/) · [Docs](https://docs.vapi.ai/) |
| Retell AI | Platform for building and deploying phone voice agents | [Site](https://www.retellai.com/) · [Docs](https://docs.retellai.com/) |
| ElevenLabs Agents | ElevenLabs' conversational agent platform (formerly Conversational AI) combining its STT, TTS and third-party LLMs | [Docs](https://elevenlabs.io/docs/eleven-agents/overview) |
| Bland | Enterprise phone-call agent platform | [Site](https://www.bland.ai/) |
| Pipecat Cloud | Daily's managed hosting for Pipecat agents | [Docs](https://docs.pipecat.ai/pipecat-cloud/introduction) |
| LiveKit Cloud | Managed LiveKit media servers and agent hosting | [Site](https://livekit.com/) |

### Open speech-to-speech and full-duplex models

End-to-end models that take audio in and produce audio out, avoiding a separate STT/TTS cascade. Full-duplex models listen and speak simultaneously, handling backchannels and interruptions natively.

| Name | Description | Links |
|---|---|---|
| Moshi | Kyutai's full-duplex speech-to-speech foundation model with the Mimi neural codec; the first widely available open full-duplex model (2024) | [Repo](https://github.com/kyutai-labs/moshi) · [Models](https://huggingface.co/collections/kyutai/moshi-v01-release-66eaeaf3302bef6bd9ad7acd) |
| PersonaPlex | NVIDIA's 7B full-duplex conversational model built on the Moshi architecture, with voice and role (persona) conditioning | [Repo](https://github.com/NVIDIA/personaplex) · [Model](https://huggingface.co/nvidia/personaplex-7b-v1) |
| NemotronLabs VoiceChat | NVIDIA's 11B end-to-end full-duplex speech model with barge-in handling and tool calling (2026) | [Model](https://huggingface.co/nvidia/NVIDIA-NemotronLabs-VoiceChat-11B) · [Code](https://github.com/NVIDIA-NeMo/Speech) |
| Ultravox | Speech-native LLM that projects audio directly into a text LLM's embedding space, skipping a separate ASR stage; releases built on Llama, Gemma, Qwen and GLM backbones | [Repo](https://github.com/fixie-ai/ultravox) · [Models](https://huggingface.co/fixie-ai) |
| Qwen3-Omni | Alibaba's natively end-to-end omni-modal model (text, audio, image, video in; text and real-time speech out); successor to Qwen2.5-Omni | [Repo](https://github.com/QwenLM/Qwen3-Omni) · [Model](https://huggingface.co/Qwen/Qwen3-Omni-30B-A3B-Instruct) |
| Step-Audio 2 | StepFun's end-to-end audio LLM for audio understanding and speech conversation | [Repo](https://github.com/stepfun-ai/Step-Audio2) · [Model](https://huggingface.co/stepfun-ai/Step-Audio-2-mini) |
| Kimi-Audio | Moonshot AI's audio foundation model for understanding, generation and conversation | [Repo](https://github.com/MoonshotAI/Kimi-Audio) · [Model](https://huggingface.co/moonshotai/Kimi-Audio-7B-Instruct) |
| MiniCPM-o | OpenBMB's on-device omni-modal model with real-time speech conversation | [Repo](https://github.com/OpenBMB/MiniCPM-V) |
| Fun-Audio-Chat | Alibaba Tongyi's large audio language model for low-latency voice interaction | [Repo](https://github.com/QwenAudio/Fun-Audio-Chat) · [Model](https://huggingface.co/FunAudioLLM/Fun-Audio-Chat-8B) |
| MOSS-Speech | Fudan OpenMOSS's speech-to-speech model that generates spoken responses without intermediate text | [Repo](https://github.com/OpenMOSS/MOSS-Speech) |
| Hibiki / Hibiki-Zero | Kyutai's streaming simultaneous speech-to-speech translation models | [Hibiki](https://github.com/kyutai-labs/hibiki) · [Hibiki-Zero](https://github.com/kyutai-labs/hibiki-zero) |

### Turn-taking, VAD and wake words

| Name | Description | Links |
|---|---|---|
| Silero VAD | Small, fast voice activity detector; default VAD in many voice frameworks | [Repo](https://github.com/snakers4/silero-vad) |
| Smart Turn | Pipecat's open audio-based end-of-turn detection model | [Repo](https://github.com/pipecat-ai/smart-turn) · [Model](https://huggingface.co/pipecat-ai/smart-turn-v3) |
| LiveKit turn detector | Text-based end-of-utterance model used by LiveKit Agents | [Model](https://huggingface.co/livekit/turn-detector) |
| TEN VAD / TEN Turn Detection | Low-latency VAD and full-duplex turn-detection models from the TEN project | [VAD](https://github.com/TEN-framework/ten-vad) · [Turn detection](https://github.com/TEN-framework/ten-turn-detection) |
| Parakeet realtime EOU | NVIDIA 120M streaming ASR model that also emits end-of-utterance tokens | [Model](https://huggingface.co/nvidia/parakeet_realtime_eou_120m-v1) |
| openWakeWord | Open-source wake-word detection with custom-trainable models | [Repo](https://github.com/dscripka/openWakeWord) |
| Porcupine | Picovoice's on-device wake-word engine (commercial with free tier) | [Repo](https://github.com/Picovoice/porcupine) |

---

## Speech-to-text (ASR)

### Open ASR models

| Name | Description | Links |
|---|---|---|
| NVIDIA Parakeet | Fast FastConformer CTC/TDT/RNN-T models. `parakeet-tdt-0.6b-v3` covers 25 European languages; `parakeet-unified-en-0.6b` serves offline and streaming from one model | [v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) · [v2 (English)](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2) · [Unified](https://huggingface.co/nvidia/parakeet-unified-en-0.6b) |
| NVIDIA Canary | Multilingual ASR and speech translation. Canary-Qwen-2.5B pairs a FastConformer encoder with a Qwen LLM decoder; Canary-1B-v2 covers 25 European languages | [Canary-Qwen-2.5B](https://huggingface.co/nvidia/canary-qwen-2.5b) · [Canary-1B-v2](https://huggingface.co/nvidia/canary-1b-v2) · [Canary-1B-Flash](https://huggingface.co/nvidia/canary-1b-flash) |
| NVIDIA Nemotron ASR Streaming | Cache-aware streaming ASR for voice agents; English and a 40-locale multilingual variant | [English](https://huggingface.co/nvidia/nemotron-speech-streaming-en-0.6b) · [Multilingual](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b) |
| Whisper | OpenAI's multilingual ASR and translation model (2022); still the most widely deployed baseline. `large-v3-turbo` is a pruned, faster large-v3 | [Repo](https://github.com/openai/whisper) · [large-v3-turbo](https://huggingface.co/openai/whisper-large-v3-turbo) |
| Granite Speech | IBM's Apache-2.0 speech models: LLM-based Granite Speech 4.1 (2B) and compact CTC-based Granite Speech 5.0 TurboCTC (470M) for edge devices | [Models](https://huggingface.co/ibm-granite/granite-speech-4.1-2b) · [5.0 TurboCTC](https://huggingface.co/ibm-granite/granite-speech-5.0-470m-turboctc) · [Repo](https://github.com/ibm-granite/granite-speech-models) |
| Cohere Transcribe | Cohere's 2B open-weight (Apache-2.0) ASR model, released March 2026 | [Model](https://huggingface.co/CohereLabs/cohere-transcribe-03-2026) |
| Qwen3-ASR | Alibaba Qwen's multilingual ASR (0.6B / 1.7B) with language identification, plus a forced aligner for timestamps | [Repo](https://github.com/QwenLM/Qwen3-ASR) · [Model](https://huggingface.co/Qwen/Qwen3-ASR-1.7B) |
| Voxtral | Mistral's speech-understanding models (Mini 3B, Small 24B) for transcription, audio Q&A and function calling from voice; Voxtral Mini Realtime is a natively streaming 4B transcription model | [Mini 3B](https://huggingface.co/mistralai/Voxtral-Mini-3B-2507) · [Small 24B](https://huggingface.co/mistralai/Voxtral-Small-24B-2507) · [Realtime 4B](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602) |
| Kyutai STT | Streaming ASR based on delayed-streams modelling, designed for real-time voice agents (English; English/French) | [Repo](https://github.com/kyutai-labs/delayed-streams-modeling) · [Model](https://huggingface.co/kyutai/stt-2.6b-en) |
| Moonshine | On-device, low-latency streaming ASR and voice toolkit for edge devices, with Python, JavaScript/WASM and mobile bindings | [Repo](https://github.com/moonshine-ai/moonshine) · [Models](https://huggingface.co/moonshine-ai) |
| VibeVoice-ASR | Microsoft's long-form ASR that transcribes up to 60 minutes in one pass with speaker labels and timestamps; streaming variants available | [Repo](https://github.com/microsoft/VibeVoice) · [Model](https://huggingface.co/microsoft/VibeVoice-ASR) |
| Fun-ASR | Alibaba Tongyi's LLM-based ASR (Fun-ASR-Nano), successor line to Paraformer | [Repo](https://github.com/QwenAudio/Fun-ASR) · [Model](https://huggingface.co/FunAudioLLM/Fun-ASR-Nano-2512) |
| SenseVoice | Multilingual ASR with emotion recognition and audio-event detection | [Repo](https://github.com/QwenAudio/SenseVoice) |
| Distil-Whisper | Distilled Whisper, about 6× faster and 50% smaller (*stale*: largely superseded by large-v3-turbo) | [Repo](https://github.com/huggingface/distil-whisper) |

### Hosted ASR

| Name | Description | Links |
|---|---|---|
| OpenAI transcription | `gpt-4o-transcribe` / `gpt-4o-mini-transcribe` and streaming realtime transcription models | [Docs](https://developers.openai.com/api/docs/guides/speech-to-text) |
| ElevenLabs Scribe | Batch and realtime speech-to-text with diarisation and audio-event tagging | [Docs](https://elevenlabs.io/docs/overview/capabilities/speech-to-text) |
| Deepgram | Nova models for batch/streaming ASR and Flux, a streaming model with built-in end-of-turn detection for voice agents | [Docs](https://developers.deepgram.com/docs/) |
| AssemblyAI | Universal models for batch and streaming ASR with speech-understanding features | [Docs](https://www.assemblyai.com/docs) |
| Speechmatics | Multilingual batch and realtime ASR, including on-premises deployment | [Docs](https://docs.speechmatics.com/) |
| Soniox | Multilingual realtime ASR and translation | [Docs](https://soniox.com/docs) |

### ASR runtimes and tooling

| Name | Description | Links |
|---|---|---|
| whisper.cpp | C/C++ Whisper inference for CPUs, GPUs and mobile | [Repo](https://github.com/ggml-org/whisper.cpp) |
| faster-whisper | CTranslate2-based Whisper reimplementation, up to several times faster with lower memory | [Repo](https://github.com/SYSTRAN/faster-whisper) |
| WhisperX | Word-level timestamps and speaker diarisation on top of faster-whisper | [Repo](https://github.com/m-bain/whisperX) |
| NeMo Speech | NVIDIA's training and inference framework for Parakeet, Canary, Magpie and Nemotron speech models (repository renamed from NeMo) | [Repo](https://github.com/NVIDIA-NeMo/Speech) |
| sherpa-onnx | Offline ASR, TTS, VAD, diarisation and keyword spotting on ONNX Runtime for embedded, mobile and server targets | [Repo](https://github.com/k2-fsa/sherpa-onnx) |
| Argmax OSS (WhisperKit) | On-device speech AI for Apple silicon, including WhisperKit (repository renamed to argmax-oss-swift) | [Repo](https://github.com/argmaxinc/argmax-oss-swift) |
| MLX Audio | TTS, STT and speech-to-speech on Apple's MLX framework | [Repo](https://github.com/Blaizzy/mlx-audio) |
| WhisperLiveKit | Real-time local STT server with streaming ASR, diarisation, translation and OpenAI/Deepgram-compatible APIs | [Repo](https://github.com/QuentinFuxa/WhisperLiveKit) |
| WhisperLive | Near-real-time Whisper transcription server | [Repo](https://github.com/collabora/WhisperLive) |
| RealtimeSTT | Low-latency Python STT library with VAD and wake-word activation | [Repo](https://github.com/KoljaB/RealtimeSTT) |
| FunASR | Alibaba's speech toolkit (ASR, VAD, punctuation, diarisation) | [Repo](https://github.com/modelscope/FunASR) |
| WeNet | Production-oriented end-to-end ASR toolkit | [Repo](https://github.com/wenet-e2e/wenet) |
| Vosk | Lightweight offline ASR for 20+ languages | [Repo](https://github.com/alphacep/vosk-api) |
| pyannote.audio | Speaker diarisation toolkit and models | [Repo](https://github.com/pyannote/pyannote-audio) |
| Insanely Fast Whisper | CLI for high-throughput Whisper transcription on GPUs | [Repo](https://github.com/Vaibhavs10/insanely-fast-whisper) |
| Whisper Standalone Win | Standalone Whisper / Faster-Whisper executables | [Repo](https://github.com/Purfview/whisper-standalone-win) |
| Whisperfile | Single-file Whisper distribution, part of llamafile | [Repo](https://github.com/mozilla-ai/llamafile) |
| BlahST | Lean speech-to-text input for any Linux window | [Repo](https://github.com/QuantiusBenignus/BlahST) |
| Whisper Medusa ⚠️ | Whisper with Medusa heads for faster decoding (archived) | [Repo](https://github.com/aiola-lab/whisper-medusa) |

### Audio-language models

Models that reason over speech, sounds and music rather than only transcribing.

| Name | Description | Links |
|---|---|---|
| Audio Flamingo | NVIDIA's series of audio-understanding language models for speech, sound and music | [Repo](https://github.com/NVIDIA/audio-flamingo) |
| Step-Audio-R1 | StepFun's audio reasoning model | [Repo](https://github.com/stepfun-ai/Step-Audio-R1) · [Model](https://huggingface.co/stepfun-ai/Step-Audio-R1.1) |
| MOSS-Audio | OpenMOSS model for captioning, question answering and reasoning over speech, sounds and music | [Repo](https://github.com/OpenMOSS/MOSS-Audio) |
| Qwen2-Audio | Audio-language model for speech understanding (2024; superseded by Qwen2.5-Omni and Qwen3-Omni) | [Model](https://huggingface.co/Qwen/Qwen2-Audio-7B) |

---

## Text-to-speech (TTS)

### Open TTS models

Licences vary widely and several leading open-weight models are non-commercial; check each model card before production use.

| Name | Description | Links |
|---|---|---|
| Kokoro | 82M-parameter Apache-2.0 TTS that runs in real time on CPU; fixed voice set, no cloning | [Model](https://huggingface.co/hexgrad/Kokoro-82M) · [Repo](https://github.com/hexgrad/kokoro) · [ONNX](https://github.com/thewh1teagle/kokoro-onnx) · [FastAPI server](https://github.com/remsky/Kokoro-FastAPI) · [Kokoros (Rust)](https://github.com/lucasjinreal/Kokoros) · [kokoro-js](https://www.npmjs.com/package/kokoro-js) |
| Fish Audio (S2 Pro, Drama 3) | Fish Speech successors: S2 Pro is a dual-autoregressive model with inline prosody and emotion control across 80+ languages; Drama 3 is a mixture-of-experts model for multi-speaker, long-form content (custom licences) | [Repo](https://github.com/fishaudio/fish-speech) · [S2 Pro](https://huggingface.co/fishaudio/s2-pro) · [Drama 3](https://huggingface.co/fishaudio/drama-3) |
| Qwen3-TTS | Alibaba Qwen's Apache-2.0 TTS family (0.6B / 1.7B) with streaming, voice cloning and voice design from text descriptions across 10 languages | [Repo](https://github.com/QwenLM/Qwen3-TTS) · [Model](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-Base) |
| Chatterbox | Resemble AI's MIT-licensed zero-shot TTS with emotion-exaggeration control; Turbo, Flash (block-diffusion, streaming), Nano and multilingual variants | [Repo](https://github.com/resemble-ai/chatterbox) · [Models](https://huggingface.co/ResembleAI) |
| VibeVoice | Microsoft's long-form, multi-speaker conversational TTS (up to four speakers), plus a 0.5B realtime streaming model | [Repo](https://github.com/microsoft/VibeVoice) · [1.5B](https://huggingface.co/microsoft/VibeVoice-1.5B) · [Realtime 0.5B](https://huggingface.co/microsoft/VibeVoice-Realtime-0.5B) |
| Voxtral TTS | Mistral's 4B open-weight TTS for voice agents, 9 languages, with preset voices and voice adaptation (CC BY-NC 4.0) | [Model](https://huggingface.co/mistralai/Voxtral-4B-TTS-2603) · [Blog](https://mistral.ai/news/voxtral-tts) |
| Higgs Audio / Higgs TTS | Boson AI's text-audio foundation models; Higgs TTS 3 targets expressive conversational speech in 100+ languages (research/non-commercial licence with a creator grant) | [Repo](https://github.com/boson-ai/higgs-audio) · [Higgs TTS 3](https://huggingface.co/bosonai/higgs-tts-3-4b) |
| ZONOS2 | Zyphra's Apache-2.0 mixture-of-experts TTS with voice cloning; successor to Zonos v0.1 | [Repo](https://github.com/Zyphra/ZONOS2) · [Model](https://huggingface.co/Zyphra/ZONOS2) |
| IndexTTS | Bilibili's controllable zero-shot TTS; IndexTTS-2 adds emotion control and precise duration control | [Repo](https://github.com/index-tts/index-tts) · [Model](https://huggingface.co/IndexTeam/IndexTTS-2) |
| CosyVoice | Alibaba Tongyi's multilingual streaming TTS; CosyVoice 3 is the latest generation | [Repo](https://github.com/QwenAudio/CosyVoice) · [CosyVoice 3](https://huggingface.co/FunAudioLLM/Fun-CosyVoice3-0.5B-2512) |
| Step-Audio-EditX | StepFun's 3B LLM-based model for editing emotion, speaking style and paralinguistics, with zero-shot TTS | [Repo](https://github.com/stepfun-ai/Step-Audio-EditX) · [Model](https://huggingface.co/stepfun-ai/Step-Audio-EditX) |
| Sesame CSM | Conversational Speech Model (1B) that conditions on dialogue history for context-appropriate prosody | [Repo](https://github.com/SesameAILabs/csm) · [Model](https://huggingface.co/sesame/csm-1b) |
| Dia / Dia2 | Nari Labs' dialogue TTS generating multi-speaker conversation with non-verbal sounds; Dia2 adds real-time streaming | [Dia2](https://github.com/nari-labs/dia2) · [Dia](https://github.com/nari-labs/dia) · [Model](https://huggingface.co/nari-labs/Dia2-2B) |
| Orpheus | Canopy Labs' Llama-based 3B emotive TTS with streaming and multilingual research releases | [Repo](https://github.com/canopyai/Orpheus-TTS) · [Model](https://huggingface.co/canopylabs/orpheus-3b-0.1-ft) |
| Kyutai TTS / Pocket TTS | Streaming TTS built on delayed-streams modelling (1.6B, English/French), and Pocket TTS, a small model designed to run on CPU | [Repo](https://github.com/kyutai-labs/delayed-streams-modeling) · [Pocket TTS](https://github.com/kyutai-labs/pocket-tts) · [Model](https://huggingface.co/kyutai/tts-1.6b-en_fr) |
| Maya1 | Maya Research's Apache-2.0 TTS combining natural-language voice descriptions with inline emotion tags | [Model](https://huggingface.co/maya-research/maya1) |
| VoxCPM | OpenBMB's tokeniser-free multilingual TTS with voice design and cloning | [Repo](https://github.com/OpenBMB/VoxCPM) · [Model](https://huggingface.co/openbmb/VoxCPM2) |
| MOSS-TTS / MOSS-TTSD | OpenMOSS model family for long-form speech, multi-speaker dialogue, voice design and streaming TTS; includes a 100M CPU model | [MOSS-TTS](https://github.com/OpenMOSS/MOSS-TTS) · [MOSS-TTSD](https://github.com/OpenMOSS/MOSS-TTSD) · [Nano](https://github.com/OpenMOSS/MOSS-TTS-Nano) |
| NeuTTS | Neuphonic's on-device TTS with voice cloning (Air, Nano and later variants, GGUF builds) | [Repo](https://github.com/neuphonic/neutts) · [Model](https://huggingface.co/neuphonic/neutts-air) |
| Magpie TTS | NVIDIA's multilingual 357M TTS (NVIDIA Open Model License) | [Model](https://huggingface.co/nvidia/magpie_tts_multilingual_357m) |
| F5-TTS | Flow-matching TTS with zero-shot voice cloning | [Repo](https://github.com/SWivid/F5-TTS) |
| GPT-SoVITS | Few-shot voice cloning and TTS from about one minute of audio | [Repo](https://github.com/RVC-Boss/GPT-SoVITS) |
| MegaTTS 3 | ByteDance's lightweight diffusion-transformer zero-shot TTS | [Repo](https://github.com/bytedance/MegaTTS3) |
| ZipVoice | k2-fsa's fast flow-matching zero-shot TTS, including a dialogue variant | [Repo](https://github.com/k2-fsa/ZipVoice) |
| XTTS / Coqui TTS | XTTS-v2 voice-cloning model and the Coqui TTS toolkit; Coqui (the company) closed in 2024 and the toolkit is maintained in the Idiap fork | [Maintained fork](https://github.com/idiap/coqui-ai-TTS) · [XTTS-v2](https://huggingface.co/coqui/XTTS-v2) |
| Piper ⚠️ | Fast local neural TTS widely used in Home Assistant; continued as piper1-gpl | [Successor](https://github.com/OHF-Voice/piper1-gpl) · [Original](https://github.com/rhasspy/piper) |
| OuteTTS | LLM-based TTS with llama.cpp and ONNX support | [Repo](https://github.com/edwko/OuteTTS) |
| ChatTTS | TTS optimised for conversational dialogue | [Repo](https://github.com/2noise/ChatTTS) |
| Spark-TTS | Qwen-based single-stream TTS with controllable voice attributes (CC BY-NC-SA; *stale*: no activity since April 2025) | [Repo](https://github.com/SparkAudio/Spark-TTS) |
| Amphion | OpenMMLab audio generation toolkit (MaskGCT, Vevo and others) | [Repo](https://github.com/open-mmlab/Amphion) |
| OpenVoice | Instant voice cloning from MIT and MyShell (little activity since April 2025) | [Repo](https://github.com/myshell-ai/OpenVoice) |
| MeloTTS | Multilingual, CPU-friendly TTS (*stale*) | [Repo](https://github.com/myshell-ai/MeloTTS) |
| Parler-TTS | Controllable TTS via natural-language voice descriptions (*stale*; influential for description-based voice design) | [Repo](https://github.com/huggingface/parler-tts) |
| Bark | Suno's text-prompted generative audio including non-speech sounds (*stale*; historically important) | [Repo](https://github.com/suno-ai/bark) |
| StyleTTS 2 | Style-diffusion TTS; basis of Kokoro (*stale*) | [Repo](https://github.com/yl4579/StyleTTS2) |

### Hosted TTS

| Name | Description | Links |
|---|---|---|
| ElevenLabs | Eleven v3 (expressive, audio tags) and Flash (low-latency) models, voice cloning and voice design | [Docs](https://elevenlabs.io/docs/overview/capabilities/text-to-speech) |
| OpenAI TTS | `gpt-4o-mini-tts` with promptable speaking style, and earlier `tts-1` models | [Docs](https://developers.openai.com/api/docs/guides/text-to-speech) · [Demo](https://www.openai.fm/) |
| Cartesia Sonic | Low-latency streaming TTS based on state-space models, aimed at voice agents | [Docs](https://docs.cartesia.ai/) |
| Google Gemini TTS | Controllable single- and multi-speaker speech generation via the Gemini API | [Docs](https://ai.google.dev/gemini-api/docs/speech-generation) |
| Hume Octave | LLM-based TTS that interprets the meaning of text for delivery, with voice design from prompts | [Docs](https://dev.hume.ai/voice/docs/text-to-speech-tts/overview) |
| Inworld TTS | Low-latency TTS for real-time applications; training and modelling code is open | [Docs](https://docs.inworld.ai/) · [Repo](https://github.com/inworld-ai/tts) |
| Rime | TTS aimed at conversational and telephony use | [Docs](https://docs.rime.ai/) |
| Deepgram Aura | Low-latency TTS for voice agents | [Docs](https://developers.deepgram.com/docs/text-to-speech) |

### TTS servers & applications

| Name | Description | Links |
|---|---|---|
| Speaches | OpenAI-compatible server for STT, translation and TTS with open models | [Repo](https://github.com/speaches-ai/speaches) |
| RealtimeTTS | Low-latency Python streaming TTS library over many engines | [Repo](https://github.com/KoljaB/RealtimeTTS) |
| ebook2audiobook | Audiobooks from e-books with voice cloning | [Repo](https://github.com/DrewThomasson/ebook2audiobook) · [Piper variant](https://github.com/DrewThomasson/ebook2audiobookpiper-tts) |
| Podcastfy | Open-source alternative to NotebookLM's podcast feature | [Repo](https://github.com/souzatharsis/podcastfy) |
| pyVideoTrans | Video translation with dubbing and subtitles | [Repo](https://github.com/jianchang512/pyvideotrans) |
| openedai-speech ⚠️ | OpenAI-compatible TTS server (XTTS / Piper); archived, see Speaches | [Repo](https://github.com/matatonic/openedai-speech) |

### Language-specific: German

| Name | Description | Links |
|---|---|---|
| Thorsten-Voice | Free, offline German voice dataset and models | [Repo](https://github.com/thorstenMueller/Thorsten-Voice) |
| German TTS on Hugging Face | Model search | [Search](https://huggingface.co/models?search=German%20tts) |

---

## Voice assistants & applications

| Name | Description | Links |
|---|---|---|
| Home Assistant Assist | Local voice assistant pipeline in Home Assistant using the Wyoming protocol for STT, TTS and wake-word services | [Wyoming](https://github.com/OHF-Voice/wyoming) · [Docs](https://www.home-assistant.io/voice_control/) |
| GLaDOS | Low-latency local voice assistant with interruption handling | [Repo](https://github.com/dnhkng/GLaDOS) |
| Open-LLM-VTuber | Hands-free voice interaction with an animated avatar | [Repo](https://github.com/Open-LLM-VTuber/Open-LLM-VTuber) |
| Speech Note | Offline STT, TTS and translation app for Linux | [Repo](https://github.com/mkiol/dsnote) |

---

## Audio processing

| Name | Description | Links |
|---|---|---|
| ClearerVoice-Studio | Speech enhancement, separation and super-resolution | [Repo](https://github.com/modelscope/ClearerVoice-Studio) |
| Demucs | Hybrid music source separation; the original Meta repository is archived and maintenance continues in the author's fork | [Repo](https://github.com/adefossez/demucs) · [Original ⚠️](https://github.com/facebookresearch/demucs) |
| python-audio-separator | CLI and Python package for stem separation using UVR models | [Repo](https://github.com/nomadkaraoke/python-audio-separator) |
| Ultimate Vocal Remover | GUI for vocal and instrument separation | [Repo](https://github.com/Anjok07/ultimatevocalremovergui) |
| Applio | Voice conversion (RVC) | [Repo](https://github.com/IAHispano/Applio) |
| DeepFilterNet | Real-time speech noise suppression (*stale*; still widely used) | [Repo](https://github.com/Rikorose/DeepFilterNet) |
| Seed-VC ⚠️ | Zero-shot voice conversion (archived) | [Repo](https://github.com/Plachtaa/seed-vc) |

---

## Music & audio generation

| Name | Description | Links |
|---|---|---|
| ACE-Step 1.5 | Open music generation model running locally on CUDA, Apple, AMD and Intel hardware; successor to ACE-Step v1 | [Repo](https://github.com/ace-step/ACE-Step-1.5) · [Model](https://huggingface.co/ACE-Step/Ace-Step1.5) |
| YuE | Full-song lyrics-to-music generation; YuE2 adds symbolic planning and music editing | [Repo](https://github.com/multimodal-art-projection/YuE) |
| HeartMuLa | Open music generation model family | [Repo](https://github.com/HeartMuLa/heartlib) |
| DiffRhythm | Latent-diffusion full-length song generation | [Repo](https://github.com/ASLP-lab/DiffRhythm) |
| Magenta RealTime | Google's open-weights live (streaming, interactive) music generation model | [Repo](https://github.com/magenta/magenta-realtime) |
| Stable Audio Open | Text-to-audio for samples and sound effects, with Stability's training/inference tools | [Model](https://huggingface.co/stabilityai/stable-audio-open-1.0) · [stable-audio-tools](https://github.com/Stability-AI/stable-audio-tools) · [RC tools (UI)](https://github.com/RoyalCities/RC-stable-audio-tools) |
| AudioCraft | Meta's library for MusicGen, AudioGen and related models | [Repo](https://github.com/facebookresearch/audiocraft) |
| TangoFlux | Flow-matching text-to-audio generation | [Repo](https://github.com/declare-lab/TangoFlux) |
| MMAudio | Video-to-audio (Foley) synthesis | [Repo](https://github.com/hkchengrex/MMAudio) |
| HunyuanVideo-Foley | Tencent's multimodal Foley audio generation for video | [Repo](https://github.com/Tencent-Hunyuan/HunyuanVideo-Foley) |
| AudioLDM 2 | Latent-diffusion text-to-audio and text-to-music (*stale*; historically important) | [Repo](https://github.com/haoheliu/AudioLDM2) |

---

## Benchmarks & guides

| Name | Description | Links |
|---|---|---|
| Open ASR Leaderboard | Hugging Face benchmark of open and hosted ASR models on accuracy (WER) and speed (RTFx) | [Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) · [Repo](https://github.com/huggingface/open_asr_leaderboard) |
| TTS Arena | Crowd-ranked blind TTS comparison | [Arena](https://huggingface.co/spaces/TTS-AGI/TTS-Arena-V2) |
| Artificial Analysis speech | Independent leaderboards for TTS, STT and speech-to-speech models and providers | [TTS arena](https://artificialanalysis.ai/text-to-speech/arena) · [STT](https://artificialanalysis.ai/speech-to-text/non-streaming) |
| Full-Duplex-Bench | Benchmark for turn-taking, overlap and interruption handling in full-duplex spoken dialogue models | [Repo](https://github.com/DanielLin94144/Full-Duplex-Bench) |
| VoiceBench | Benchmark for LLM-based voice assistants | [Repo](https://github.com/MatthewCYM/VoiceBench) |
| AudioBench | Benchmark suite for audio-language models | [Repo](https://github.com/AudioLLMs/AudioBench) |
| Voice AI & Voice Agents primer | Long-form technical guide to building voice agents (latency, turn-taking, pipelines, telephony) | [Guide](https://voiceaiandvoiceagents.com/) |
| Speech Trident | Curated survey of speech representation, codec and speech-language model research | [Repo](https://github.com/ga642381/speech-trident) |
| Open TTS Tracker | Tracker of open-access TTS models (*stale*: not updated since early 2025) | [Repo](https://github.com/Vaibhavs10/open-tts-tracker) |

**See also:** [Agent](Agent) · [Frameworks](Frameworks) · [Protocols](Protocols) · [Models](Models) · [Evaluation](Evaluation) · [Lists](Lists) · [Glossary](Glossary)

*Last reviewed: October 2026*

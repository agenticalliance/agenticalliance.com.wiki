# Audio & Voice

Open models and tools for speech recognition, speech synthesis, voice agents and audio generation.

> ⚠️ = archived or no longer maintained upstream; a successor is listed where one exists.

**Contents:** [Speech-to-text](#speech-to-text-asr) · [Text-to-speech](#text-to-speech-tts) · [Voice agents & assistants](#voice-agents--assistants) · [Audio processing](#audio-processing) · [Music & audio generation](#music--audio-generation) · [Benchmarks & guides](#benchmarks--guides)

---

## Speech-to-text (ASR)

### Whisper and derivatives

| Project | Description |
|---|---|
| [Whisper](https://github.com/openai/whisper) | OpenAI's multilingual speech recognition model |
| [Whisper Turbo](https://github.com/openai/whisper/discussions/2363) | Faster, pruned large-v3 variant |
| [WhisperX](https://github.com/m-bain/whisperX) | Word-level timestamps and speaker diarisation |
| [Distil-Whisper](https://github.com/huggingface/distil-whisper) | Distilled Whisper: about 6× faster and 50% smaller |
| [Insanely Fast Whisper](https://github.com/Vaibhavs10/insanely-fast-whisper) | CLI for high-throughput Whisper transcription |
| [WhisperKit](https://github.com/argmaxinc/WhisperKit) | On-device Whisper for Apple silicon ([blog](https://www.takeargmax.com/blog/whisperkit)) |
| [Whisper Standalone Win](https://github.com/Purfview/whisper-standalone-win) | Standalone Whisper / Faster-Whisper executables |
| [Whisperfile](https://github.com/mozilla-ai/llamafile) | Single-file Whisper distribution, part of llamafile |
| [Whisper Medusa](https://github.com/aiola-lab/whisper-medusa) ⚠️ | Whisper with Medusa heads for faster decoding |
| [BlahST](https://github.com/QuantiusBenignus/BlahST) | Lean speech-to-text input for any Linux window |

*Tip:* see this [thread on reducing Whisper hallucinations](https://www.reddit.com/r/LocalLLaMA/comments/1fx7ri8/comment/lql41mk/).

### Other ASR models

| Project | Description |
|---|---|
| [Canary](https://huggingface.co/nvidia/canary-1b-flash) | NVIDIA multilingual ASR and speech translation |
| [Moonshine](https://github.com/moonshine-ai/moonshine) | Very low-latency ASR for edge devices |
| [SenseVoice](https://github.com/QwenAudio/SenseVoice) | Multilingual ASR with emotion and audio-event detection |
| [Qwen2-Audio-7B](https://huggingface.co/Qwen/Qwen2-Audio-7B) | Audio-language model for speech understanding |

---

## Text-to-speech (TTS)

### Notable model families

| Model | Variants & tooling |
|---|---|
| **Kokoro** (82M) | [Model](https://huggingface.co/hexgrad/Kokoro-82M) · [ONNX](https://huggingface.co/onnx-community/Kokoro-82M-ONNX) · [FastAPI server](https://github.com/remsky/Kokoro-FastAPI) · [Kokoros (Rust)](https://github.com/lucasjinreal/Kokoros) · [kokoro-js](https://www.npmjs.com/package/kokoro-js) |
| **Fish Speech** | [v1.4](https://huggingface.co/fishaudio/fish-speech-1.4) · [v1.5](https://huggingface.co/fishaudio/fish-speech-1.5) |
| **XTTS** (Coqui) | [v1](https://huggingface.co/coqui/XTTS-v1) · [v2](https://huggingface.co/coqui/XTTS-v2) · [Coqui TTS (maintained fork)](https://github.com/idiap/coqui-ai-TTS) |
| **OuteTTS** | [v0.2 (ONNX / WebGPU)](https://huggingface.co/onnx-community/OuteTTS-0.2-500M) · [v0.3](https://huggingface.co/collections/OuteAI/outetts-03-6786b1ebc7aeb757bc17a2fa) |
| **CosyVoice** | [Repo](https://github.com/QwenAudio/CosyVoice): multilingual voice generation (formerly part of FunAudioLLM) |

### Other TTS models & engines

| Project | Description |
|---|---|
| [F5-TTS](https://github.com/SWivid/F5-TTS) | Flow-matching TTS with zero-shot voice cloning |
| [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS) | Few-shot voice cloning from about 1 minute of audio |
| [OpenVoice](https://github.com/myshell-ai/OpenVoice) | Instant voice cloning (MIT & MyShell) |
| [MeloTTS](https://github.com/myshell-ai/MeloTTS) | Multilingual, CPU-friendly TTS |
| [Parler TTS](https://github.com/huggingface/parler-tts) | Controllable TTS via natural-language voice descriptions |
| [Bark](https://github.com/suno-ai/bark) | Text-prompted generative audio, including non-speech sounds |
| [ChatTTS](https://huggingface.co/2Noise/ChatTTS) | TTS optimised for conversational dialogue |
| [VoiceCraft](https://github.com/jasonppy/VoiceCraft) | Zero-shot speech editing and TTS |
| [MaskGCT](https://huggingface.co/amphion/MaskGCT) | Non-autoregressive zero-shot TTS |
| [MARS5-TTS](https://github.com/Camb-ai/MARS5-TTS) | Prosody-rich TTS from CAMB.AI |
| [MetaVoice](https://github.com/metavoiceio/metavoice-src) | Expressive, human-like TTS foundation model |
| [WhisperSpeech](https://github.com/WhisperSpeech/WhisperSpeech) | TTS built by inverting Whisper |
| [Pheme](https://github.com/PolyAI-LDN/pheme) | Efficient conversational TTS framework |
| [Piper](https://github.com/rhasspy/piper) ⚠️ | Fast local neural TTS; continued as [piper1-gpl](https://github.com/OHF-Voice/piper1-gpl) |
| [Auralis](https://github.com/astramind-ai/Auralis) | Speed-focused TTS inference engine |
| [OpenAI TTS](https://platform.openai.com/docs/guides/text-to-speech) | Hosted TTS API (commercial) |

### TTS servers & applications

| Project | Description |
|---|---|
| [Speaches](https://github.com/speaches-ai/speaches) | OpenAI-compatible server for STT, translation and TTS |
| [openedai-speech](https://github.com/matatonic/openedai-speech) ⚠️ | OpenAI-compatible TTS server (XTTS / Piper) |
| [ebook2audiobook](https://github.com/DrewThomasson/ebook2audiobook) | Audiobooks from e-books with voice cloning ([Piper variant](https://github.com/DrewThomasson/ebook2audiobookpiper-tts)) |
| [Podcastfy](https://github.com/souzatharsis/podcastfy) | Open-source alternative to NotebookLM's podcast feature |
| [voice-text-reader](https://github.com/dynamiccreator/voice-text-reader) | Real-time TTS reading of large text files |

### Language-specific: German

| Project | Description |
|---|---|
| [Thorsten-Voice](https://github.com/thorstenMueller/Thorsten-Voice) | Free, offline, high-quality German voice |
| [German TTS on Hugging Face](https://huggingface.co/models?search=German%20tts) | Model search |

---

## Voice agents & assistants

| Project | Description |
|---|---|
| [Moshi](https://huggingface.co/collections/kyutai/moshi-v01-release-66eaeaf3302bef6bd9ad7acd) | Kyutai's full-duplex speech-to-speech foundation model |
| [Speech-to-Speech](https://github.com/huggingface/speech-to-speech) | Hugging Face's modular open-source voice-agent pipeline |
| [OmniAudio-2.6B](https://huggingface.co/NexaAIDev/OmniAudio-2.6B) | Audio-language model for edge devices |
| [GLaDOS](https://github.com/dnhkng/GLaDOS) | Low-latency local voice assistant |
| [KokoDOS](https://github.com/kaminoer/KokoDOS) | GLaDOS fork using Kokoro TTS |
| [Weebo](https://github.com/amanvirparhar/weebo) | Real-time speech-to-speech chatbot (Whisper, Llama, Kokoro) |
| [voicechat2](https://github.com/lhl/voicechat2) | Local STT → LLM → TTS voice chat |
| [Open-LLM-VTuber](https://github.com/Open-LLM-VTuber/Open-LLM-VTuber) | Hands-free voice interaction with an animated avatar |
| [Voqal](https://github.com/voqal/voqal) | Voice-native AI agent for developers |
| [BUD-E](https://github.com/LAION-AI/natural_voice_assistant) | LAION's natural voice assistant |
| [Speech Note](https://github.com/mkiol/dsnote) | Offline STT, TTS and translation app for Linux |
| [Univerbal](https://www.univerbal.app/) · [YourTeacher.ai](https://yourteacher.ai/) | AI language tutors (commercial) |

---

## Audio processing

| Project | Description |
|---|---|
| [ClearerVoice-Studio](https://github.com/modelscope/ClearerVoice-Studio) | Speech enhancement, separation and super-resolution |
| [DeepFilter Lambda](https://github.com/duohub-ai/deepfilter-lambda-container) | Containerised DeepFilterNet noise suppression |
| [Applio](https://github.com/IAHispano/Applio) | Voice conversion (RVC) |
| [DenseAV](https://github.com/mhamilton723/DenseAV) | Self-supervised audio-visual grounding (CVPR 2024) |

---

## Music & audio generation

| Project | Description |
|---|---|
| [Stable Audio Open](https://huggingface.co/stabilityai/stable-audio-open-1.0) | Text-to-audio for samples and sound effects |
| [RC Stable Audio Tools](https://github.com/RoyalCities/RC-stable-audio-tools) | Gradio interface for stable-audio models |
| [AudioLDM 2](https://github.com/haoheliu/AudioLDM2) | Text-to-audio and text-to-music |
| [AudioCraft Plus](https://github.com/GrandaddyShmax/audiocraft_plus) | Extended UI for Meta's AudioCraft / MusicGen |
| [Audialab EDM Elements](https://huggingface.co/adlb/Audialab_EDM_Elements) | EDM sample generator |
| [LANDR](https://www.landr.com/) | AI mastering (commercial) |

---

## Benchmarks & guides

| Resource | Description |
|---|---|
| [Open ASR Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) | Speech-recognition benchmark |
| [TTS Arena](https://huggingface.co/spaces/TTS-AGI/TTS-Arena) | Crowd-ranked TTS leaderboard |
| [Open TTS Tracker](https://github.com/Vaibhavs10/open-tts-tracker) | Tracker of open-access TTS models |
| [SOTA ASR tooling](https://amgadhasan.substack.com/p/sota-asr-tooling-long-form-transcription) | Comparison of long-form transcription tools |
| [Voice cloning tutorial](https://techshinobi.org/posts/voice-vits/) | VITS-based voice cloning walkthrough |

*Last reviewed: October 2026*

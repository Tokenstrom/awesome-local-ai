# Awesome Local AI

[Deutsche Fassung](README.de.md)

A curated list of 79 AI tools you can run on your own computer, each with install commands for Linux, macOS and Windows that you can copy and paste.

Chat, coding, images, video, speech and music. Everything here is free to use and runs locally; most of it is open source, and the license column tells you which is which. Each tool has a page with a short description, hardware needs and the commands to get it running. The list is maintained by [Tokenstrom](https://tokenstrom.com), where every tool also has a longer guide with use cases, tips and common pitfalls.

## Contents

- [Chat & Assistant](#chat--assistant) (33)
- [Coding](#coding) (6)
- [Image generation](#image-generation) (5)
- [Image editing](#image-editing) (4)
- [Video](#video) (7)
- [Text to speech](#text-to-speech) (6)
- [Speech to text](#speech-to-text) (11)
- [Music](#music) (3)
- [Documents](#documents) (4)
- [Try without installing](#try-without-installing)

**Recently added:** [llmfit](tools/llmfit.md) (added 2027-01-02), [goose](tools/goose.md) (added 2027-01-01), [VoxCPM2](tools/voxcpm.md) (added 2027-01-01), [Ultimate Music Studio (YuE2 Studio)](tools/yue2-studio.md) (added 2026-12-31), [Koharu](tools/koharu.md) (added 2026-12-31), [Invoke (InvokeAI)](tools/invoke.md) (added 2026-12-25)

## Chat & Assistant

Local language models – your own ChatGPT, with no data leaving your machine.

| Tool | What it does | Level | Hardware | License |
|---|---|---|---|---|
| [Ollama](tools/ollama.md) | The easiest way to run AI models like Gemma, Qwen or Llama locally. | Beginner | CPU works, GPU is better. 8 GB VRAM: gemma4:e4b · 16–24 GB: qwen3.5:27b | MIT |
| [Open WebUI](tools/open-webui.md) | An interface like ChatGPT – but for your local models. | Beginner | same as Ollama | Open WebUI License (BSD-3 with branding clause) |
| [Jan](tools/jan.md) | Your own ChatGPT as an app – load models with a click, everything stays offline. | Beginner | 8 GB RAM for small models (3B), 16 GB for 7–8B · NVIDIA, AMD, and Apple graphics are supported | Apache-2.0 |
| [KoboldCpp](tools/koboldcpp.md) | Launch a single file and chat locally – with image, speech and music features included. | Some experience | CPU is enough · GPU speeds things up considerably · Apple Silicon supported | AGPL-3.0 |
| [Project NOMAD](tools/project-nomad.md) | Your own offline server with Wikipedia, maps and a local AI assistant, and it keeps running without any internet at all. | Some experience | Without AI: 4 GB RAM, 5–10 GB storage · with the AI Assistant: around 25 GB storage or more · recommended: 32 GB RAM and a GPU like the RTX 3060 | Apache-2.0 |
| [Hob](tools/hob.md) | Desktop app for local AI: picks the right model for you, chats offline and works with PDFs and files. | Beginner | 8 GB RAM minimum (16 GB recommended, 32 GB+ for the best models) · 10–25 GB free storage · Mac with Apple silicon only | MIT |
| [Unsloth Studio](tools/unsloth-studio.md) | A local interface that lets you not only run language models but also fine-tune them on your own data | Some experience | CPU is enough for chatting (GGUF mode) · training needs a GPU (NVIDIA, AMD or Intel) | AGPL-3.0 (Studio interface), Apache 2.0 (Unsloth core) |
| [LM Studio](tools/lm-studio.md) | A desktop app for local language models: find a model, download it and start chatting offline right away, no terminal required. | Beginner | 16 GB RAM recommended · Windows x64 with AVX2 or ARM, GPU with 4 GB+ VRAM recommended · Mac: Apple Silicon only (M1 or newer), macOS 14 or later · Linux x64/ARM64 as an AppImage | Proprietary, but free to use (LM Studio terms of use) |
| [OpenClaw](tools/openclaw.md) | A personal AI agent on your own computer that you control from a chat app and that gets tasks done for you | Some experience | CPU is enough with a cloud model (your own API key) · GPU recommended for local models via Ollama | MIT |
| [Local Deep Research](tools/local-deep-research.md) | Your own “Deep Research” AI: searches the web and your documents and writes reports with sources – locally. | Some experience | CPU is enough (slow) · GPU with 12–16 GB VRAM or more recommended for models like gpt-oss:20b | MIT |
| [TextGen (formerly text-generation-webui)](tools/textgen.md) | A desktop app for local language models: unzip, double-click, chat – no installation, no cloud. | Beginner | CPU is enough for small models · GPU (NVIDIA/AMD/Vulkan) or Apple Silicon much faster | AGPL-3.0 |
| [Nod](tools/nod-n8n.md) | An AI agent with its own computer: it gets things done for you on real websites and asks first. | Some experience | An ordinary PC is enough with a cloud model · local agent: approx. 2 GB download, virtualization (KVM/WSL 2) · local LLM needs a powerful GPU | Apache-2.0 |
| [llama.cpp](tools/llama-cpp.md) | The engine behind Ollama and LM Studio – ready to use directly, with a built-in chat interface in your browser. | Some experience | CPU is enough for small models · GPU or Apple Silicon with plenty of memory for large ones | MIT |
| [Llama App (Hugging Face)](tools/llama-app.md) | The official desktop app for llama.cpp: pick a model, load it with one click and chat locally. | Beginner | CPU is enough for small models · 16 GB RAM or a GPU makes it much smoother | MIT (llama.cpp and Llama Windows) |
| [Orkas](tools/orkas.md) | Desktop app with an entire AI team: a lead agent hands out tasks to 16 specialist agents | Some experience | CPU is enough (cloud model or external local model) · for local models, 16 GB RAM or a GPU depending on size | MIT |
| [LLM Hub](tools/llm-hub.md) | One app for local AI chat, images, video and music – on phone and PC, completely offline | Beginner | Recent smartphone or PC with 16 GB RAM · Mac only with Apple silicon and macOS 26 | PolyForm Noncommercial 1.0.0 (source available, free for personal use, commercial use only with permission) |
| [Locally Uncensored](tools/locally-uncensored.md) | One desktop app for everything: chat, images, video and a coding agent powered by local AI, no terminal required | Beginner | Chat: CPU with 8 GB RAM is enough for 3B models · Images/video from 6–8 GB VRAM · Mac: Apple Silicon only (beta) | AGPL-3.0 |
| [Project Maya](tools/project-maya.md) | Runs huge open language models like GLM-5.3-Flash on a single gaming graphics card – with chat in your browser. | Advanced | NVIDIA RTX 20 or newer (or some AMD cards with ROCm 7) · at least 32 GB RAM, ideally 88 GB+ of RAM and VRAM combined · fast NVMe SSD with 75–470 GB free | MIT (models have their own licenses) |
| [Odysseus](tools/odysseus.md) | Self-hosted AI workspace with chat, agents, research, documents, email and notes. | Some experience | CPU is enough for small models · GPU (NVIDIA/AMD) much faster | AGPL-3.0-or-later |
| [Atomic Chat](tools/atomic-chat.md) | Desktop app for local language models with built-in model search, an image and audio studio, and one-click agent launch | Beginner | CPU is enough for small models · 8 GB RAM for 3B, 16 GB for 7B, 32 GB for 13B · GPU (Vulkan/Metal) speeds things up | Apache-2.0 |
| [LM Studio Bionic](tools/lm-studio-bionic.md) | An AI agent as a desktop app: local models work with your folders, PDFs, spreadsheets and presentations | Beginner | Runs on your own computer · 16 GB RAM or a GPU with 8 GB VRAM (video memory) for usable models; more memory = bigger models | Proprietary, free with local models (cloud models optional and paid) |
| [InferSSD / WiCi Infer](tools/inferssd.md) | Streams the experts of giant MoE models from your SSD, so 800B models can run on ordinary PCs. | Some experience | Small models from about 8 GB RAM · Large MoE models need a fast NVMe SSD with 250–500 GB of free space and a GPU with 16 GB+ VRAM or a Mac with plenty of unified memory | Apache-2.0 |
| [Linger](tools/linger.md) | A personal AI agent with memory that runs locally and uses large models on ordinary hardware. | Some experience | Mac with Apple silicon and 16 GB+ · Windows/Linux x64, NVIDIA with 8 GB+ VRAM + 32 GB RAM recommended | Linger Open Source License (Apache 2.0 with additional terms) |
| [LocalAI](tools/localai.md) | Your own AI server for chat, images, speech and video – runs entirely on your machine, even without a GPU. | Some experience | CPU is enough · a GPU (NVIDIA, AMD, Vulkan) makes it much faster | MIT |
| [AnythingLLM Desktop](tools/anythingllm.md) | Desktop app for chatting with your own PDFs and documents – local, private and zero setup. | Beginner | CPU is enough for small models · much faster with 16 GB+ RAM, a GPU or Apple Silicon | MIT |
| [DeepTutor](tools/deeptutor.md) | Your personal AI tutor: explains material, creates quizzes and learns from your own documents. | Some experience | CPU is enough for the app · for local models, a GPU with 8 GB VRAM or more or Apple Silicon is recommended | Apache-2.0 |
| [LLM Wiki](tools/llm-wiki.md) | A desktop app that automatically builds a linked AI wiki from your PDFs, Office files and notes | Beginner | CPU is enough for the app · local models via Ollama need 8 GB+ RAM, a GPU speeds things up · macOS on Apple Silicon only | GPL-3.0 |
| [OpenWork](tools/openwork.md) | A desktop app where AI agents work with your local files: a free alternative to Claude Cowork. | Beginner | A CPU is enough with a cloud model (your own API key) · running locally via Ollama: 16 GB RAM or a GPU with 8 GB VRAM recommended | MIT (except the ee/ team module, which is source-available only) |
| [Strata](tools/strata.md) | Local AI engine with a desktop app: runs even very large language models on your gaming PC or Mac. | Some experience | NVIDIA RTX, supported AMD Radeon or Intel Arc GPU (Arc on Linux only), or an Apple Silicon Mac with macOS 15 or later · VRAM and RAM requirements depend on the model · SSD recommended | MIT |
| [oMLX](tools/omlx.md) | Local AI server for Apple Silicon Macs with a menu bar app, built-in chat and model downloads | Beginner | Apple Silicon Macs only (M1–M5) with macOS 15 Sequoia or later · 16 GB RAM or more recommended | Apache-2.0 |
| [Magnitude](tools/magnitude.md) | Local AI app that spreads large language models across GPU, RAM and SSD – no professional hardware required | Beginner | CPU is enough · Apple Silicon, NVIDIA, AMD or Intel GPU much faster · fast NVMe SSD helps with large models | Apache-2.0 |
| [Hermes Agent](tools/hermes-agent.md) | Personal AI agent from Nous Research that remembers you and learns from the tasks it completes. | Some experience | CPU is enough for the agent · for local models with Ollama, a GPU with at least 8–12 GB VRAM or a Mac with 16 GB+ is recommended | MIT |
| [llmfit](tools/llmfit.md) | Shows you which language models will really run smoothly on your computer – before you download them. | Beginner | CPU is enough · detects NVIDIA, AMD and Intel GPUs as well as Apple Silicon | MIT |

## Coding

AI assistants that code with you – in the terminal or in your editor.

| Tool | What it does | Level | Hardware | License |
|---|---|---|---|---|
| [Aider](tools/aider.md) | An AI pair programmer in your terminal that writes code right in your project. | Some experience | qwen3-coder:30b needs about 20 GB (V)RAM · smaller: qwen2.5-coder:7b | Apache-2.0 |
| [OpenCode](tools/opencode.md) | The most popular open coding agent: plans, writes and tests code right inside your project. | Some experience | qwen3-coder:30b needs about 20 GB of (V)RAM · Cloud models work on any computer | MIT |
| [Continue](tools/continue.md) | AI autocomplete and chat right inside VS Code – with local models. | Beginner | Autocomplete: qwen2.5-coder:1.5b runs almost anywhere | Apache-2.0 |
| [T3 Code](tools/t3-code.md) | One interface for all your coding agents: run Claude Code, Codex, OpenCode and more from a single window. | Some experience | CPU is enough · the connected agent does the heavy lifting | MIT |
| [Orca](tools/orca-ide.md) | Desktop app that lets multiple AI coding agents work in parallel – each in its own workspace. | Some experience | CPU is enough (the agents or their models do the heavy lifting) | MIT |
| [goose](tools/goose.md) | Free AI agent for desktop and terminal that writes, runs and tests code – with local models too. | Beginner | Any PC will do with a cloud provider · local models: lots of RAM or a GPU, depending on model size | Apache-2.0 |

## Image generation

Turn text into images: from quick sketches to photorealistic scenes.

| Tool | What it does | Level | Hardware | License |
|---|---|---|---|---|
| [ComfyUI](tools/comfyui.md) | The pro tool for image and video AI – with ready-made templates. | Some experience | NVIDIA GPU with 8 GB or more recommended, Apple Silicon works too | GPL-3.0 |
| [SDXL Turbo](tools/sdxl-turbo.md) | Images from text in under a second – perfect for a first taste in Colab. | Beginner | 8 GB VRAM or more, Colab T4 is enough | Stability AI Non-Commercial |
| [Easy Diffusion](tools/easy-diffusion.md) | Generate images from text with a one-click installer – controlled from your browser, fully offline on your machine. | Beginner | CPU works (slowly) · NVIDIA/AMD GPU with 2 GB VRAM or more, or Apple M1–M4 · at least 8 GB RAM, 25 GB free disk space | MIT-like with usage restrictions (CreativeML Open RAIL-M) |
| [Stability Matrix](tools/stability-matrix.md) | One program installs and manages ComfyUI, Forge, Fooocus and more – with a shared model library. | Beginner | Nvidia GPU with at least 6–8 GB VRAM recommended · Mac with Apple Silicon only · plenty of disk space for models | AGPL-3.0 (source code); prebuilt binaries under a separate EULA |
| [Invoke (InvokeAI)](tools/invoke.md) | Creative studio for AI images with canvas, layers and gallery – entirely on your computer. | Beginner | GPU with at least 4 GB VRAM (SD 1.5), 8 GB for SDXL/Z-Image · Nvidia GTX 16xx or newer, AMD, Intel Arc · Mac with M1 or newer, 16 GB RAM recommended | Apache 2.0 (models have their own licenses) |

## Image editing

Upscale, sharpen and remove backgrounds from photos – in one click.

| Tool | What it does | Level | Hardware | License |
|---|---|---|---|---|
| [Upscayl](tools/upscayl.md) | Upscale and sharpen photos with AI – as a regular desktop app. | Beginner | GPU with Vulkan support (almost any graphics card) | AGPL-3.0 |
| [rembg](tools/rembg.md) | Automatically remove the background from photos. | Beginner | CPU is enough | MIT |
| [Krita AI Diffusion](tools/krita-ai-diffusion.md) | AI plugin for the painting app Krita: remove objects, extend images and upscale them. | Some experience | GPU with 6 GB VRAM or more recommended (Nvidia from RTX 2060, AMD, Intel Arc from 8 GB) · Mac from M1 · CPU works but is very slow | GPL-3.0 |
| [Koharu](tools/koharu.md) | A desktop manga translator that detects text, removes it from the image and drops in the translation. | Some experience | GPU required: NVIDIA Turing or newer (driver R580+), AMD via ROCm, or Apple Silicon · Vulkan also works, but is slower | MIT or Apache-2.0 (your choice) |

## Video

Generate short video clips from text or a still image.

| Tool | What it does | Level | Hardware | License |
|---|---|---|---|---|
| [Wan 2.2](tools/wan.md) | Generate videos from text or an image – one of the best open video models. | Advanced | NVIDIA GPU with 8 GB VRAM or more, ideally 24 GB (e.g. RTX 3090/4090), 32 GB RAM, about 17 GB of disk space | Apache-2.0 |
| [LTX Desktop](tools/ltx-desktop.md) | Open-source app from Lightricks: generate videos with sound locally using LTX-2.5 and cut them right in the editor. | Some experience | NVIDIA GPU with CUDA and at least 24 GB VRAM (32 GB recommended), 32 GB RAM, 100 GB+ free storage · Mac: Apple Silicon with macOS 26 or later, 48 GB+ RAM for full local generation | Apache-2.0 (app); model weights under a separate LTX community license |
| [Phosphene](tools/phosphene.md) | Mac app for AI videos with sound, images, voices and songs – runs completely offline once the models are downloaded. | Beginner | Macs with Apple silicon only (M1 or later) · 16 GB RAM or more, 32 GB+ for everything · approx. 40 GB of free storage | MIT (app); models have their own licenses |
| [MoneyPrinterTurbo](tools/moneyprinterturbo.md) | Enter a topic and get a finished short video with script, voice, subtitles and music. | Some experience | CPU is enough (at least 4 cores, 4 GB RAM) · no GPU needed | MIT |
| [AutoClip](tools/autoclip.md) | Turns long podcasts, interviews and talks into finished short clips with subtitles, straight from a link. | Beginner | CPU is enough · GPU speeds up transcription and local models | MIT |
| [FreeVideo](tools/freevideo.md) | Generates AI video clips with MiniMax H3 on your own computer, with as little as 8 GB of VRAM. | Beginner | NVIDIA GPU with 8 GB VRAM or more + 16 GB RAM · Mac with Apple Silicon (preview version, tested with 24 GB) | Apache 2.0 (code) · MiniMax H3 Community License (model, with usage restrictions) |
| [HyperFrames](tools/hyperframes.md) | HeyGen's open-source video toolkit: your AI agent builds clips in HTML, and you render them locally as MP4. | Advanced | A CPU is enough · requires Node.js 22.19+ and FFmpeg | Apache-2.0 |

## Text to speech

Natural-sounding voices that read text aloud, including in German.

| Tool | What it does | Level | Hardware | License |
|---|---|---|---|---|
| [Piper](tools/piper.md) | Fast, natural-sounding text-to-speech voices – including German, no graphics card needed. | Beginner | CPU is enough | GPL-3.0 |
| [Chatterbox](tools/chatterbox.md) | Expressive voices in 23 languages – and voice cloning from just a few seconds of audio. | Some experience | NVIDIA GPU recommended, Colab T4 is enough | MIT |
| [Voicebox](tools/voicebox.md) | A local AI voice studio: clone voices, have text read aloud and dictate, all without the cloud | Some experience | CPU is enough (e.g. with Kokoro) · GPU or Apple Silicon is much faster | MIT |
| [VoiceStudio](tools/voicestudio.md) | A local ElevenLabs alternative: clone voices, create audiobooks and dub videos, all on your own machine | Beginner | CPU is enough (slower) · NVIDIA GPU or Apple Silicon (M-series chip) much faster | AGPL-3.0 (app), models under their own licenses |
| [Yovoice](tools/yovoice.md) | Offline voice studio: read text aloud, clone voices and even generate songs – no cloud, no per-character fees | Beginner | CPU is enough (Linux uses CPU by default, Vulkan GPU optional) · Mac with Apple Silicon via Metal · NVIDIA GPU on Windows much faster · Song model approx. 10 GB | Apache-2.0 (some models have their own license) |
| [VoxCPM2](tools/voxcpm.md) | Clone voices or invent them from a description – in 30 languages, including German, with a browser interface. | Some experience | NVIDIA GPU with approx. 8 GB VRAM recommended · Apple Silicon possible · CPU works but is slow | Apache-2.0 |

## Speech to text

Automatically transcribe voice recordings, interviews and videos.

| Tool | What it does | Level | Hardware | License |
|---|---|---|---|---|
| [Buzz](tools/buzz.md) | Transcribe audio and video with a click – as a regular desktop app. | Beginner | CPU is enough, GPU is faster | MIT |
| [Handy](tools/handy.md) | Dictate instead of typing – press a key, speak, and the text lands in any app. | Beginner | CPU is enough (Parakeet V3), faster with a GPU · models 0.5–1.6 GB | MIT |
| [faster-whisper](tools/faster-whisper.md) | Speech recognition with Whisper – up to four times faster, for your own scripts. | Some experience | CPU works (int8), NVIDIA GPU is much faster | MIT |
| [OpenWhispr](tools/openwhispr.md) | A dictation app for every OS: hit a hotkey, speak, and your text lands right in the active app. | Beginner | CPU is enough · a GPU or Apple Silicon speeds up local recognition | MIT |
| [Hex](tools/hex-diktat.md) | Local dictation: hold a key, speak, let go – and the text lands right in whatever app you're using. | Beginner | CPU is enough · Mac: Apple Silicon only | MIT |
| [Yogurt](tools/yogurt.md) | A desktop app that records, transcribes and summarizes video calls locally, with no cloud and no subscription. | Beginner | at least 8 GB RAM · Mac with Apple Silicon only (macOS 14.4+) · about 20 GB of free storage for the models | MIT |
| [Meetily](tools/meetily.md) | A meeting assistant that records your calls, transcribes them locally and writes you a summary | Beginner | CPU is enough (Windows: x64 with AVX2) · Apple Silicon or a GPU makes it faster | MIT |
| [noScribe](tools/noscribe.md) | Transcribes interviews and conversations offline, identifies who's speaking and comes with its own correction editor. | Beginner | CPU is enough · NVIDIA GPU (RTX 20xx+, 6 GB VRAM or more) is much faster · Mac: Apple Silicon, macOS 14 or later | GPL-3.0 |
| [Vibe](tools/vibe-transcribe.md) | A desktop app that transcribes audio and video offline, with subtitles, speaker detection and translation. | Beginner | CPU is enough · GPU (NVIDIA/AMD/Intel) or Apple Silicon is much faster | MIT |
| [OpenLess](tools/openless.md) | Hold a key, speak, let go: your words land as clean text right at the cursor in any app. | Beginner | CPU is enough · macOS 14+, Windows 10/11 (64-bit), Linux x86_64 | AGPL-3.0 (from 2.0; 1.x under MIT) |
| [Anarlog](tools/anarlog.md) | AI notepad for meetings: records, transcribes and summarizes – with no bot in the call. | Beginner | Mac with macOS 15 or later (live only with Apple Silicon) · Windows/Linux: x64 CPU with AVX2 | MIT (enterprise parts commercial) |

## Music

Full songs with vocals from a short description.

| Tool | What it does | Level | Hardware | License |
|---|---|---|---|---|
| [ACE-Step 1.5](tools/ace-step.md) | Generate complete songs with vocals from a text prompt. | Some experience | NVIDIA GPU recommended, XL models need 12 GB VRAM or more | MIT |
| [ACE Music V1 Flash](tools/ace-music-v1-flash.md) | Full songs with vocals from a short description – running locally and generated faster than they play. | Some experience | GPU with 8 GB VRAM or more, or Apple Silicon · CPU possible but slow · approx. 13 GB disk space | Apache-2.0 (code) · Model weights: ACE Music v1 Flash Community License |
| [Ultimate Music Studio (YuE2 Studio)](tools/yue2-studio.md) | A music studio for your own PC: full songs with vocals from a style and lyrics, complete with an editable score. | Beginner | GPU with 6 GB VRAM or more recommended (NVIDIA fastest, AMD/Intel experimental) · CPU very slow · 4–10 GB of storage per model set | App: MIT · YuE2 models: CC BY-NC 4.0 with additional permission for individual creators |

## Documents

Turn PDFs and Office files into clean text for AI.

| Tool | What it does | Level | Hardware | License |
|---|---|---|---|---|
| [Docling](tools/docling.md) | Turn PDFs, Word files and PowerPoint decks into clean Markdown, tables included. | Beginner | CPU is enough | MIT |
| [LiteParse](tools/liteparse.md) | Turns PDFs, scans and Office files into clean, AI-ready text or Markdown – fast and fully local | Some experience | CPU is enough, no GPU needed · OCRia-nano models around 60–75 MB | Apache 2.0 (software) · OCRia-nano models: modified Open RAIL-M (free for personal use and small businesses) |
| [MinerU](tools/mineru.md) | Turns complex PDFs with tables, formulas and columns into clean Markdown, locally and with a web interface. | Some experience | CPU is enough (from 2 GB RAM, basic tier) · 8 GB RAM for the standard tier, faster with a GPU/Apple Silicon | MinerU Open Source License (Apache 2.0 with additional terms) |
| [GenOffice](tools/genoffice.md) | Free office suite with a built-in AI assistant – Word, Excel, PowerPoint and PDF, with local models too. | Beginner | CPU is enough · for local AI you also need a model server such as Ollama | Apache-2.0 (ee/ folder under an enterprise license) |

## Try without installing

These notebooks run in Google Colab on a free T4 GPU. Choose *Runtime → Change runtime type → T4 GPU*, then *Runtime → Run all*.

- [Ollama](https://colab.research.google.com/github/tokenstrom/awesome-local-ai/blob/main/colab/ollama.ipynb): The easiest way to run AI models like Gemma, Qwen or Llama locally.
- [SDXL Turbo](https://colab.research.google.com/github/tokenstrom/awesome-local-ai/blob/main/colab/sdxl-turbo.ipynb): Images from text in under a second – perfect for a first taste in Colab.
- [rembg](https://colab.research.google.com/github/tokenstrom/awesome-local-ai/blob/main/colab/rembg.ipynb): Automatically remove the background from photos.
- [Piper](https://colab.research.google.com/github/tokenstrom/awesome-local-ai/blob/main/colab/piper.ipynb): Fast, natural-sounding text-to-speech voices – including German, no graphics card needed.
- [Chatterbox](https://colab.research.google.com/github/tokenstrom/awesome-local-ai/blob/main/colab/chatterbox.ipynb): Expressive voices in 23 languages – and voice cloning from just a few seconds of audio.
- [faster-whisper](https://colab.research.google.com/github/tokenstrom/awesome-local-ai/blob/main/colab/faster-whisper.ipynb): Speech recognition with Whisper – up to four times faster, for your own scripts.
- [Docling](https://colab.research.google.com/github/tokenstrom/awesome-local-ai/blob/main/colab/docling.ipynb): Turn PDFs, Word files and PowerPoint decks into clean Markdown, tables included.

## Contributing

Know a tool that belongs here, or found a command that no longer works? See [CONTRIBUTING.md](CONTRIBUTING.md) or open an issue.

## License

The list is licensed under [CC BY 4.0](LICENSE): use it for anything, with a link back to this repository or to tokenstrom.com. Commands are provided as is. Read them before you run them.

---

*This file is generated from `tools.json`. Please suggest changes through an issue.*

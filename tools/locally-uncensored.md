# Locally Uncensored

**One desktop app for everything: chat, images, videos and a coding agent with local AI, no terminal required**

Locally Uncensored bundles chat with local language models, image and video generation via ComfyUI, a coding agent with diff preview and agent features like web search and MCP into one app. On first launch, a setup assistant looks for running engines such as Ollama, LM Studio, KoboldCpp or llama.cpp. If it doesn't find one, it installs an engine and, if you want, ComfyUI with a single click. The app is free and open source. There's also a cloud offering, but it's optional and paid; locally, you don't need an account.

- **Level:** Beginner
- **Hardware:** Chat: a CPU with 8 GB RAM is enough for 3B models · images/video from 6–8 GB VRAM · Mac: Apple Silicon only (beta)
- **License:** AGPL-3.0
- **Links:** [GitHub](https://github.com/PurpleDoubleD/locally-uncensored)

## Install

### Linux

```bash
# Download the right file from https://github.com/PurpleDoubleD/locally-uncensored/releases/latest:
# Locally.Uncensored_3.1.1_amd64.AppImage (runs on any distribution)
# Locally.Uncensored_3.1.1_amd64.deb (Ubuntu/Debian) or Locally.Uncensored-3.1.1-1.x86_64.rpm (Fedora/openSUSE)
# Then install with your usual package tool, e.g. by double-clicking it in your software center.
# On first launch, the setup assistant sets up the engine and ComfyUI.
```

### macOS

```bash
# Apple Silicon and macOS 14 or newer only (beta)
# Download LU_3.1.1_aarch64.dmg from https://github.com/PurpleDoubleD/locally-uncensored/releases/latest,
# open it and drag the app into your Applications folder (signed and notarized).
```

### Windows

```powershell
# From https://github.com/PurpleDoubleD/locally-uncensored/releases/latest
# download and run Locally.Uncensored_3.1.1_x64-setup.exe (recommended; the .msi is an alternative).
# If SmartScreen warns "Windows protected your PC": click "More info" and then "Run anyway".
# According to the developer, this is expected because the installer isn't signed yet.
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/locally-uncensored/

[Back to the list](../README.md)

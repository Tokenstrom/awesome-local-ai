# LTX Desktop

**Lightricks' open-source app: generate videos with sound locally using LTX-2.5 and cut them right in the built-in editor.**

LTX Desktop is the official desktop app for the open LTX video models. The default model is LTX 2.5 Fast, which generates clips with matching audio. You install the app with a regular installer, sign in to Hugging Face on first launch (the 2.5 weights are gated) and download the model. Cloud features are optional: in local mode, all your data stays on your machine.

- **Level:** Some experience
- **Hardware:** NVIDIA GPU with CUDA, 24 GB VRAM minimum (32 GB recommended), 32 GB RAM, 100 GB+ free disk space · Mac: Apple Silicon with macOS 26 or later, 48 GB+ RAM for full local generation
- **License:** Apache-2.0 (app); model weights under a separate LTX Community License
- **Links:** [Website](https://ltx.io) · [GitHub](https://github.com/Lightricks/LTX-Desktop)

## Install

### Linux

```bash
# 1. Download from https://github.com/Lightricks/LTX-Desktop/releases/latest:
#    x64: LTX-Desktop-x86_64.AppImage or LTX-Desktop-amd64.deb
#    ARM: LTX-Desktop-arm64.AppImage or LTX-Desktop-arm64.deb
# 2. Launch it. On the setup screen, sign in to Hugging Face and download the model (LTX 2.5 Fast)
# Requirement: Ubuntu 22.04+ or similar with an NVIDIA driver
```

### macOS

```bash
# 1. Download LTX-Desktop-arm64.dmg from https://github.com/Lightricks/LTX-Desktop/releases/latest
# 2. Install and launch the app, sign in to Hugging Face during setup and download the model
# Note: local generation requires macOS 26 and Apple Silicon; 32 GB limits you to 540p/5 s, under 24 GB only via the (paid) API
```

### Windows

```powershell
# 1. Download LTX-Desktop-Setup.exe from https://github.com/Lightricks/LTX-Desktop/releases/latest
# 2. Install and launch it
# 3. On the setup screen, sign in to Hugging Face and download the model (LTX 2.5 Fast)
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/ltx-desktop/

[Back to the list](../README.md)

# OpenWork

**A desktop app where AI agents work with your local files: a free alternative to Claude Cowork.**

OpenWork is a desktop app for macOS, Windows and Linux. In it, AI agents work directly on your files. They can sort documents, summarize them or revise them. It's built on OpenCode and supports more than 50 model providers. You can bring your own API keys or run everything locally through Ollama. That gives you a Claude Cowork-style assistant that handles tasks on its own, with no subscription.

- **Level:** Beginner
- **Hardware:** A CPU is enough with a cloud model (your own API key) · running locally via Ollama: 16 GB RAM or a GPU with 8 GB VRAM recommended
- **License:** MIT (except the ee/ team module, which is source-available only)
- **Links:** [Website](https://openworklabs.com) · [GitHub](https://github.com/different-ai/openwork)

## Install

### Linux

```bash
# Download the AppImage (x86_64). Version taken from the official download page
wget https://github.com/different-ai/openwork/releases/download/v0.18.75/openwork-linux-x86_64-0.18.75.AppImage
# Make it executable and launch it
chmod +x openwork-linux-x86_64-0.18.75.AppImage
./openwork-linux-x86_64-0.18.75.AppImage
# For local models, install Ollama first and pull a model
```

### macOS

```bash
# Download the matching .dmg (Apple Silicon M1+ or Intel):
# https://github.com/different-ai/openwork/releases/download/v0.18.75/openwork-mac-arm64-0.18.75.dmg
# https://github.com/different-ai/openwork/releases/download/v0.18.75/openwork-mac-x64-0.18.75.dmg
# Open the .dmg and drag OpenWork into your Applications folder
```

### Windows

```powershell
# Download and run the installer (x64)
Invoke-WebRequest -Uri https://github.com/different-ai/openwork/releases/download/v0.18.75/openwork-win-x64-0.18.75.exe -OutFile openwork-setup.exe
.\openwork-setup.exe
# On ARM devices, use openwork-win-arm64-0.18.75.exe from the same release
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/openwork/

[Back to the list](../README.md)

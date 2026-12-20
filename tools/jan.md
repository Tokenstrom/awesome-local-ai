# Jan

**Your own ChatGPT as an app – load models with a click, everything stays offline.**

Jan is a desktop app for local language models: pick a model in the built-in Hub, download it, start typing – no terminal and no account. Your chats never leave your computer.
If you want, Jan also talks to cloud providers and offers a local, OpenAI-compatible server (localhost:1337) that other programs can use.

- **Level:** Beginner
- **Hardware:** 8 GB RAM for small models (3B), 16 GB for 7–8B · NVIDIA, AMD, and Apple graphics are supported
- **License:** Apache-2.0
- **Links:** [Website](https://jan.ai) · [GitHub](https://github.com/janhq/jan)

## Install

### Linux

```bash
# Set up Flatpak (Ubuntu/Debian; on Fedora and Linux Mint it's already there):
sudo apt install -y flatpak
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install -y --user flathub ai.jan.Jan
flatpak run ai.jan.Jan
# In Jan, click "Hub" on the left, choose a model (e.g. Gemma or Qwen, to fit your memory), "Download", then "Use"
```

### macOS

```bash
# Get the app: https://jan.ai (Download → macOS), drag it to "Applications" and launch it
# In Jan, click "Hub" on the left, choose a model, "Download", then "Use"
```

### Windows

```powershell
winget install Jan.Jan
# Open Jan from the Start menu, click "Hub" on the left, choose a model, "Download", then "Use"
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/jan/

[Back to the list](../README.md)

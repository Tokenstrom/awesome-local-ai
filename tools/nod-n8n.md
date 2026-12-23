# Nod

**An AI agent with its own computer: it gets things done for you on real websites and checks with you first.**

Nod is a desktop app from the n8n team. Inside it, a personal agent works in an isolated environment with its own browser. It chases unpaid invoices, prepares you for meetings or cancels free trials, and asks you before it does anything important. You choose the language model: an API key (OpenAI, Anthropic, Gemini, OpenRouter …), your ChatGPT Plus subscription or a local model via Ollama or LM Studio. Heads-up: Nod sends usage data to n8n by default. You can turn that off under Settings → Privacy & data → Share usage data.

- **Level:** Some experience
- **Hardware:** A regular PC is enough with a cloud model · local agent: approx. 2 GB download, virtualization (KVM/WSL 2) · a local LLM needs a powerful GPU
- **License:** Apache-2.0
- **Links:** [Website](https://nod.n8n.io) · [GitHub](https://github.com/n8n-io/nod)

## Install

### Linux

```bash
# Preview as a Flatpak (64-bit Intel/AMD, GNOME Keyring or KWallet required)
# 1. Add Flathub (install Flatpak through your package manager first)
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
# 2. From https://github.com/n8n-io/nod/releases, download all nod-linux-x64.flatpak.partNN files
#    and SHA256SUMS-linux-x64 into an empty folder, then run this there:
cat nod-linux-x64.flatpak.part[0-9][0-9] > nod-linux-x64.flatpak && sha256sum --check SHA256SUMS-linux-x64 && flatpak install --user ./nod-linux-x64.flatpak
# 3. Launch it (or use the application menu)
flatpak run io.n8n.Nod
```

### macOS

```bash
# macOS 14 or later
# Apple Silicon (M-series chip): https://github.com/n8n-io/nod/releases/latest/download/nod-arm64.dmg
# Intel Mac: https://github.com/n8n-io/nod/releases/latest/download/nod-x64.dmg
# Open the DMG, drag Nod into the Applications folder and launch it
# On first launch, choose "Get started" (local) or "Connect to a server"
```

### Windows

```powershell
# Windows 11 x64 (preview). The local agent needs WSL 2 and at least 20 GB of free disk space
# Download and run the installer:
# https://github.com/n8n-io/nod/releases/latest/download/nod-Setup-x64.exe
# SmartScreen may show a warning for new versions
# Then choose "Get started" and follow the WSL setup instructions
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/nod-n8n/

[Back to the list](../README.md)

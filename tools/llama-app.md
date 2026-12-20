# Llama App (Hugging Face)

**The official desktop app for llama.cpp: pick a model, load it with one click and chat locally.**

Llama App puts the llama.cpp engine into a small app in your menu bar (Mac) or system tray (Windows 11). You pick a recommended model from the Hugging Face Hub, download it with one click and chat through a web interface, with no cloud and no account. On Linux, and for command-line fans, there's the `llama` command, which launches models straight from Hugging Face and can serve an OpenAI-compatible API if you want.

- **Level:** Beginner
- **Hardware:** CPU is enough for small models · 16 GB RAM or a GPU makes it much smoother
- **License:** MIT (llama.cpp and Llama Windows)
- **Links:** [Website](https://llama.app/) · [GitHub](https://github.com/ggml-org/Llama-Windows)

## Install

### Linux

```bash
# Install the command-line version (there's no desktop app for Linux yet)
curl -LsSf https://llama.app/install.sh | sh
# Open a new terminal and check that everything worked
llama --version
# Chat with a model in the terminal
llama cli -hf LiquidAI/LFM3-Omni-2B-GGUF
# Or: start the web UI and an OpenAI-compatible API
llama serve -hf LiquidAI/LFM3-Omni-2B-GGUF
```

### macOS

```bash
# Download and install the desktop app (it then lives in the menu bar):
# https://llama.app/download/mac
# Alternatively, install just the command line
curl -LsSf https://llama.app/install.sh | sh
# Check in a new terminal
llama --version
```

### Windows

```powershell
# Download the desktop app for Windows 11 (it then lives in the system tray):
# https://llama.app/download/windows
# (alternatively, double-click the .msixbundle from https://github.com/ggml-org/Llama-Windows/releases)
# Or install just the command line in PowerShell
irm https://llama.app/install.ps1 | iex
# Check in a new terminal
llama --version
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/llama-app/

[Back to the list](../README.md)

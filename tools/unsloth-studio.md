# Unsloth Studio

**A local interface that lets you not only run language models but also fine-tune them on your own data**

Unsloth Studio is the web interface of the well-known Unsloth project. Use it to download open language models, chat with them locally and fine-tune them on your own data. A computer with a graphics card is all you need. Studio also provides an OpenAI-compatible API that lets other programs use your local models.

- **Level:** Some experience
- **Hardware:** CPU is enough for chatting (GGUF mode) · GPU needed for training (NVIDIA, AMD or Intel)
- **License:** AGPL-3.0 (Studio interface), Apache 2.0 (Unsloth core)
- **Links:** [Website](https://unsloth.ai) · [GitHub](https://github.com/unslothai/unsloth)

## Install

### Linux

```bash
# Run the official install script (also works under WSL)
curl -fsSL https://unsloth.ai/install.sh | sh

# Start Studio, then open the displayed address in your browser
unsloth studio
```

### macOS

```bash
# Install via the install script
curl -fsSL https://unsloth.ai/install.sh | sh

# Start Studio
unsloth studio

# Alternative: install as an app via Homebrew
# brew install --cask unsloth
```

### Windows

```powershell
# Run in PowerShell: installs Unsloth
irm https://unsloth.ai/install.ps1 | iex

# Start Studio, then open the displayed address in your browser
unsloth studio
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/unsloth-studio/

[Back to the list](../README.md)

# Unsloth Studio

**A local interface that doesn't just run language models but lets you fine-tune them on your own data**

Unsloth Studio is the web interface for the popular Unsloth project. You use it to download open language models, chat with them locally and fine-tune them on your own data. A computer with a graphics card is all you need. Studio also exposes an OpenAI-compatible API, so other programs can use your local models.

- **Level:** Some experience
- **Hardware:** CPU is enough for chatting (GGUF mode) · training needs a GPU (NVIDIA, AMD or Intel)
- **License:** AGPL-3.0 (Studio interface), Apache 2.0 (Unsloth core)
- **Links:** [Website](https://unsloth.ai) · [GitHub](https://github.com/unslothai/unsloth)

## Install

### Linux

```bash
# Run the official install script (works under WSL too)
curl -fsSL https://unsloth.ai/install.sh | sh

# Start Studio, then open the address shown in your browser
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

# Start Studio, then open the address shown in your browser
unsloth studio
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/unsloth-studio/

[Back to the list](../README.md)

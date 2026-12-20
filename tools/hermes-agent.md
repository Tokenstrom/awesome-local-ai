# Hermes Agent

**Personal AI agent from Nous Research that remembers you and learns from the tasks it completes.**

Hermes Agent is an AI assistant for the terminal. It remembers things across sessions and creates its own “skills” from tasks it has finished. It can also schedule recurring jobs, and if you want, you can reach it via Telegram, Discord, Signal or WhatsApp. It works with cloud providers and can also run fully locally with Ollama. The easiest way to start is “ollama launch hermes”. Pick a model that supports tool calling and has a large context window.

- **Level:** Some experience
- **Hardware:** CPU is enough for the agent · for local models with Ollama, a GPU with 8–12 GB VRAM or a Mac with 16 GB+ is recommended
- **License:** MIT
- **Links:** [Website](https://hermes-agent.nousresearch.com) · [GitHub](https://github.com/NousResearch/hermes-agent)

## Install

### Linux

```bash
# Option A: via Ollama (installs Hermes and picks a local model)
ollama launch hermes

# Option B: install Hermes directly
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
# Reload your shell and start
source ~/.bashrc
hermes
# Local with Ollama: in the setup assistant choose More providers… → Custom endpoint → http://127.0.0.1:11434/v1, leave the API key empty

# Switch models later
hermes model
```

### macOS

```bash
# Option A: via Ollama (installs Hermes and picks a local model)
ollama launch hermes

# Option B: install Hermes directly
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
# Reload your shell and start
source ~/.zshrc
hermes

# Switch models later
hermes model
```

### Windows

```powershell
# In PowerShell: install Hermes (fetches Python, Node.js, FFmpeg etc. automatically)
iex (irm https://hermes-agent.nousresearch.com/install.ps1)
# Reopen PowerShell and start
hermes
# Alternative if Ollama is installed:
ollama launch hermes
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/hermes-agent/

[Back to the list](../README.md)

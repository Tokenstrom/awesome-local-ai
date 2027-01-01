# Hermes Agent

**Personal AI agent from Nous Research that remembers you and learns from the tasks it completes.**

Hermes Agent is an AI assistant for the terminal. It remembers things across sessions, creates its own “skills” from completed tasks, schedules recurring jobs and, if you like, can also be reached via Telegram, Discord, Signal or WhatsApp. It works with cloud providers but also runs fully locally with Ollama: the easiest way to start is “ollama launch hermes”. Pick a model that supports tool calling and use a large context.

- **Level:** Some experience
- **Hardware:** CPU is enough for the agent · for local models with Ollama, a GPU with at least 8–12 GB VRAM or a Mac with 16 GB+ is recommended
- **License:** MIT
- **Links:** [Website](https://hermes-agent.nousresearch.com) · [GitHub](https://github.com/NousResearch/hermes-agent)

## Install

### Linux

```bash
# Option A: via Ollama (installs Hermes and selects a local model)
ollama launch hermes

# Option B: install Hermes directly
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
# Reload the shell and start
source ~/.bashrc
hermes
# Local with Ollama: in the wizard, More providers… → Custom endpoint → http://127.0.0.1:11434/v1, leave the API key empty

# Switch models later
hermes model
```

### macOS

```bash
# Option A: via Ollama (installs Hermes and selects a local model)
ollama launch hermes

# Option B: install Hermes directly
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
# Reload the shell and start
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

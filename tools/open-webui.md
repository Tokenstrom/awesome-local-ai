# Open WebUI

**An interface like ChatGPT – but for your local models.**

Open WebUI runs in your browser and connects to Ollama automatically. You get chat history, file uploads, image analysis and a choice of multiple models.
Requirement: Ollama is installed.

- **Level:** Beginner
- **Hardware:** same as Ollama
- **License:** Open WebUI License (BSD-3 with branding clause)
- **Links:** [Website](https://openwebui.com) · [GitHub](https://github.com/open-webui/open-webui)

## Install

### Linux

```bash
# One-time: install uv (Python package manager, no sudo needed)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
DATA_DIR=~/.open-webui uvx --python 3.11 open-webui@latest serve
# The first launch downloads about 3 GB and takes a few minutes.
# Once "Uvicorn running" appears: open http://localhost:8080 in your browser and create an account (stays local)
```

### macOS

```bash
# One-time: install uv (Python package manager, no sudo needed)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
DATA_DIR=~/.open-webui uvx --python 3.11 open-webui@latest serve
# The first launch downloads about 3 GB and takes a few minutes.
# Once "Uvicorn running" appears: open http://localhost:8080 in your browser and create an account (stays local)
```

### Windows

```powershell
# One-time: install uv (Python package manager)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
$env:Path = "$HOME\.local\bin;$env:Path"
$env:DATA_DIR = "$HOME\.open-webui"; uvx --python 3.11 open-webui@latest serve
# The first launch downloads about 3 GB and takes a few minutes.
# Once "Uvicorn running" appears: open http://localhost:8080 in your browser and create an account (stays local)
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/open-webui/

[Back to the list](../README.md)

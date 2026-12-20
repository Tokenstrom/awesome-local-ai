# Aider

**An AI pair programmer in your terminal that writes code right in your project.**

Aider reads your Git project, edits files, and makes clean commits. It works with local models via Ollama, so it's free.

- **Level:** Some experience
- **Hardware:** qwen3-coder:30b needs about 20 GB (V)RAM · smaller: qwen2.5-coder:7b
- **License:** Apache-2.0
- **Links:** [Website](https://aider.chat) · [GitHub](https://github.com/Aider-AI/aider)

## Install

### Linux

```bash
curl -LsSf https://aider.chat/install.sh | sh && source $HOME/.local/bin/env
ollama pull qwen3-coder:30b
export OLLAMA_API_BASE=http://127.0.0.1:11434
cd your-project && aider --model ollama_chat/qwen3-coder:30b
```

### macOS

```bash
curl -LsSf https://aider.chat/install.sh | sh && source $HOME/.local/bin/env
ollama pull qwen3-coder:30b
export OLLAMA_API_BASE=http://127.0.0.1:11434
cd your-project && aider --model ollama_chat/qwen3-coder:30b
```

### Windows

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://aider.chat/install.ps1 | iex"
$env:Path = "$HOME\.local\bin;$env:Path"
ollama pull qwen3-coder:30b
$env:OLLAMA_API_BASE = "http://127.0.0.1:11434"
cd your-project; aider --model ollama_chat/qwen3-coder:30b
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/aider/

[Back to the list](../README.md)

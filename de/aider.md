# Aider

**KI-Programmierpartner im Terminal, der direkt in deinem Projekt Code schreibt.**

Aider liest dein Git-Projekt, ändert Dateien und macht saubere Commits. Es funktioniert mit lokalen Modellen über Ollama, also kostenlos.

- **Niveau:** Etwas Erfahrung
- **Hardware:** qwen3-coder:30b braucht ca. 20 GB (V)RAM · kleiner: qwen2.5-coder:7b
- **Lizenz:** Apache-2.0
- **Links:** [Website](https://aider.chat) · [GitHub](https://github.com/Aider-AI/aider)

## Installation

### Linux

```bash
curl -LsSf https://aider.chat/install.sh | sh && source $HOME/.local/bin/env
ollama pull qwen3-coder:30b
export OLLAMA_API_BASE=http://127.0.0.1:11434
cd dein-projekt && aider --model ollama_chat/qwen3-coder:30b
```

### macOS

```bash
curl -LsSf https://aider.chat/install.sh | sh && source $HOME/.local/bin/env
ollama pull qwen3-coder:30b
export OLLAMA_API_BASE=http://127.0.0.1:11434
cd dein-projekt && aider --model ollama_chat/qwen3-coder:30b
```

### Windows

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://aider.chat/install.ps1 | iex"
$env:Path = "$HOME\.local\bin;$env:Path"
ollama pull qwen3-coder:30b
$env:OLLAMA_API_BASE = "http://127.0.0.1:11434"
cd dein-projekt; aider --model ollama_chat/qwen3-coder:30b
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/aider/

[Zurück zur Liste](../README.de.md)

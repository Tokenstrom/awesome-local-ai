# Continue

**KI-Autovervollständigung und Chat direkt in VS Code – mit lokalen Modellen.**

Continue ist eine Erweiterung für VS Code und JetBrains. Sie vervollständigt Code beim Tippen und beantwortet Fragen zu deinem Projekt.
In den Einstellungen von Continue wählst du Ollama als Anbieter und z. B. qwen2.5-coder als Modell.

- **Niveau:** Einsteiger
- **Hardware:** Autovervollständigung: qwen2.5-coder:1.5b läuft fast überall
- **Lizenz:** Apache-2.0
- **Links:** [Website](https://www.continue.dev) · [GitHub](https://github.com/continuedev/continue)

## Installation

### Linux

```bash
code --install-extension Continue.continue
ollama pull qwen2.5-coder:1.5b
ollama pull qwen2.5-coder:7b
```

### macOS

```bash
code --install-extension Continue.continue
ollama pull qwen2.5-coder:1.5b
ollama pull qwen2.5-coder:7b
```

### Windows

```powershell
code --install-extension Continue.continue
ollama pull qwen2.5-coder:1.5b
ollama pull qwen2.5-coder:7b
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/continue/

[Zurück zur Liste](../README.de.md)

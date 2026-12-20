# Ollama

**Der einfachste Weg, KI-Modelle wie Gemma, Qwen oder Llama lokal zu nutzen.**

Ollama lädt und startet Sprachmodelle mit einem einzigen Befehl. Alles läuft auf deinem Rechner, nichts geht ins Internet.
Fast jedes neue Open-Source-Modell gibt es hier innerhalb weniger Tage.

- **Niveau:** Einsteiger
- **Hardware:** CPU geht, besser GPU. 8 GB VRAM: gemma4:e4b · 16–24 GB: qwen3.5:27b
- **Lizenz:** MIT
- **Links:** [Website](https://ollama.com) · [GitHub](https://github.com/ollama/ollama)

[In Google Colab ausprobieren (kostenlose GPU)](https://colab.research.google.com/github/tokenstrom/awesome-local-ai/blob/main/colab/ollama.ipynb)

## Installation

### Linux

```bash
curl -fsSL https://ollama.com/install.sh | sh    # fragt nach deinem sudo-Passwort
ollama run gemma4:e4b
# Chat beenden mit /bye
```

### macOS

```bash
# App von https://ollama.com/download installieren und starten, dann im Terminal:
ollama run gemma4:e4b
```

### Windows

```powershell
winget install Ollama.Ollama
# neues Terminal öffnen, dann:
ollama run gemma4:e4b
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/ollama/

[Zurück zur Liste](../README.de.md)

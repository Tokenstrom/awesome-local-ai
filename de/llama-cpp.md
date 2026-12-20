# llama.cpp

**Der Motor hinter Ollama und LM Studio – direkt nutzbar, mit eingebauter Chat-Oberfläche im Browser.**

llama.cpp lässt Sprachmodelle im GGUF-Format auf deinem eigenen Rechner laufen, auf CPU, Nvidia-, AMD- und Apple-Grafik. Mit einem Befehl lädt es ein Modell von Hugging Face herunter und startet einen Server mit eigener Web-Chatoberfläche und OpenAI-kompatibler Schnittstelle. Du bekommst neue Modelle und Funktionen oft früher als in Programmen, die darauf aufbauen, und hast mehr Kontrolle über Einstellungen.

- **Niveau:** Etwas Erfahrung
- **Hardware:** CPU reicht für kleine Modelle · GPU oder Apple Silicon mit viel Speicher für große
- **Lizenz:** MIT
- **Links:** [Website](https://llama.app) · [GitHub](https://github.com/ggml-org/llama.cpp)

## Installation

### Linux

```bash
# llama.cpp mit dem offiziellen Installationsskript installieren
curl -LsSf https://llama.app/install.sh | sh
# alternativ über Homebrew
brew install llama.cpp

# Kleines Testmodell laden und direkt im Terminal chatten
llama cli -hf ggml-org/Qwen3.5-0.8B-GGUF

# Oder Server mit Web-Chatoberfläche starten (Adresse steht im Terminal, meist http://localhost:8080)
llama serve -hf ggml-org/Qwen3.5-0.8B-GGUF
```

### macOS

```bash
# llama.cpp mit dem offiziellen Installationsskript installieren
curl -LsSf https://llama.app/install.sh | sh
# alternativ über Homebrew
brew install llama.cpp

# Kleines Testmodell laden und direkt im Terminal chatten
llama cli -hf ggml-org/Qwen3.5-0.8B-GGUF

# Oder Server mit Web-Chatoberfläche starten (Adresse steht im Terminal, meist http://localhost:8080)
llama serve -hf ggml-org/Qwen3.5-0.8B-GGUF
```

### Windows

```powershell
# llama.cpp in der PowerShell mit dem offiziellen Skript installieren
irm https://llama.app/install.ps1 | iex
# alternativ über Winget
winget install llama.cpp

# Kleines Testmodell laden und direkt im Terminal chatten
llama cli -hf ggml-org/Qwen3.5-0.8B-GGUF

# Oder Server mit Web-Chatoberfläche starten (Adresse steht im Terminal, meist http://localhost:8080)
llama serve -hf ggml-org/Qwen3.5-0.8B-GGUF
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/llama-cpp/

[Zurück zur Liste](../README.de.md)

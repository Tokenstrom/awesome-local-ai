# llmfit

**Zeigt dir, welche Sprachmodelle auf deinem Rechner wirklich flüssig laufen – bevor du sie herunterlädst.**

llmfit erkennt Prozessor, Arbeitsspeicher, Grafikkarte und VRAM und bewertet Sprachmodelle danach, wie gut sie passen, wie schnell sie laufen und wie gut sie sind. Du brauchst nur ein Terminal; die Liste bedienst du per Tastatur, mit „llmfit serve“ gibt es auch eine Weboberfläche. Es arbeitet mit Ollama, llama.cpp, MLX, Docker Model Runner und LM Studio zusammen – chatten kannst du dann dort, denn llmfit ist selbst kein Chatprogramm.

- **Niveau:** Einsteiger
- **Hardware:** CPU reicht · erkennt NVIDIA-, AMD- und Intel-GPUs sowie Apple Silicon
- **Lizenz:** MIT
- **Links:** [GitHub](https://github.com/AlexsJones/llmfit)

## Installation

### Linux

```bash
# llmfit installieren (ohne sudo, nach ~/.local/bin)
curl -fsSL https://llmfit.axjns.dev/install.sh | sh -s -- --local

# Starten: zeigt deine Hardware und alle Modelle als Rangliste
# (/ = filtern, h = Hilfe)
llmfit

# Oder nur die Empfehlungen ausgeben
llmfit recommend
```

### macOS

```bash
# llmfit mit Homebrew installieren
brew install AlexsJones/llmfit/llmfit

# Starten: zeigt deine Hardware und alle Modelle als Rangliste
# (/ = filtern, h = Hilfe)
llmfit

# Oder nur die Empfehlungen ausgeben
llmfit recommend
```

### Windows

```powershell
# llmfit mit WinGet installieren
winget install --exact --id AlexsJones.llmfit

# Starten (am besten in einem neuen Terminalfenster)
# (/ = filtern, h = Hilfe)
llmfit

# Oder nur die Empfehlungen ausgeben
llmfit recommend
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/llmfit/

[Zurück zur Liste](../README.de.md)

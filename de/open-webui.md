# Open WebUI

**Eine Oberfläche wie ChatGPT – aber für deine lokalen Modelle.**

Open WebUI läuft im Browser und verbindet sich automatisch mit Ollama. Du bekommst Chatverlauf, Datei-Upload, Bildanalyse und mehrere Modelle zur Auswahl.
Voraussetzung: Ollama ist installiert.

- **Niveau:** Einsteiger
- **Hardware:** wie Ollama
- **Lizenz:** Open WebUI License (BSD-3 mit Branding-Klausel)
- **Links:** [Website](https://openwebui.com) · [GitHub](https://github.com/open-webui/open-webui)

## Installation

### Linux

```bash
# Einmalig: uv installieren (Paketmanager für Python, braucht kein sudo)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
DATA_DIR=~/.open-webui uvx --python 3.11 open-webui@latest serve
# Der erste Start lädt ca. 3 GB und dauert einige Minuten.
# Sobald "Uvicorn running" erscheint: im Browser http://localhost:8080 öffnen, Konto anlegen (bleibt lokal)
```

### macOS

```bash
# Einmalig: uv installieren (Paketmanager für Python, braucht kein sudo)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
DATA_DIR=~/.open-webui uvx --python 3.11 open-webui@latest serve
# Der erste Start lädt ca. 3 GB und dauert einige Minuten.
# Sobald "Uvicorn running" erscheint: im Browser http://localhost:8080 öffnen, Konto anlegen (bleibt lokal)
```

### Windows

```powershell
# Einmalig: uv installieren (Paketmanager für Python)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
$env:Path = "$HOME\.local\bin;$env:Path"
$env:DATA_DIR = "$HOME\.open-webui"; uvx --python 3.11 open-webui@latest serve
# Der erste Start lädt ca. 3 GB und dauert einige Minuten.
# Sobald "Uvicorn running" erscheint: im Browser http://localhost:8080 öffnen, Konto anlegen (bleibt lokal)
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/open-webui/

[Zurück zur Liste](../README.de.md)

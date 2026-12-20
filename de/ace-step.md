# ACE-Step 1.5

**Komplette Songs mit Gesang aus einem Text-Prompt erzeugen.**

ACE-Step erzeugt Musik in vielen Stilen inklusive Gesang und eigener Songtexte. Bedienung über eine Web-Oberfläche im Browser.

- **Niveau:** Etwas Erfahrung
- **Hardware:** NVIDIA-GPU empfohlen, XL-Modelle ab 12 GB VRAM
- **Lizenz:** MIT
- **Links:** [GitHub](https://github.com/ace-step/ACE-Step-1.5)

## Installation

### Linux

```bash
# Einmalig: uv installieren (Paketmanager für Python, braucht kein sudo)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
git clone https://github.com/ace-step/ACE-Step-1.5.git && cd ACE-Step-1.5
uv sync
uv run acestep
# Der erste Start lädt die Modelle (mehrere GB). Dann im Browser: http://localhost:7860
```

### macOS

```bash
# Fertiges Paket: siehe "MacOS users" auf https://github.com/ace-step/ACE-Step-1.5
```

### Windows

```powershell
# Fertiges Paket ohne Installation (2,4 GB): https://files.acemusic.ai/acemusic/win/ACE-Step-1.5.7z
# mit 7-Zip entpacken und dem Installationshinweis im Paket folgen
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/ace-step/

[Zurück zur Liste](../README.de.md)

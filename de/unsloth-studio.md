# Unsloth Studio

**Lokale Oberfläche, mit der du Sprachmodelle nicht nur ausführst, sondern auch mit eigenen Daten nachtrainierst**

Unsloth Studio ist die Web-Oberfläche des bekannten Unsloth-Projekts. Du lädst damit offene Sprachmodelle herunter, chattest lokal mit ihnen und kannst sie mit eigenen Daten feinabstimmen. Ein Rechner mit Grafikkarte reicht dafür. Zusätzlich stellt Studio eine OpenAI-kompatible Schnittstelle bereit, über die andere Programme deine lokalen Modelle nutzen können.

- **Niveau:** Etwas Erfahrung
- **Hardware:** Zum Chatten reicht die CPU (GGUF-Modus) · fürs Training eine GPU (NVIDIA, AMD oder Intel)
- **Lizenz:** AGPL-3.0 (Studio-Oberfläche), Apache 2.0 (Unsloth-Kern)
- **Links:** [Website](https://unsloth.ai) · [GitHub](https://github.com/unslothai/unsloth)

## Installation

### Linux

```bash
# Offizielles Installationsskript ausführen (auch unter WSL)
curl -fsSL https://unsloth.ai/install.sh | sh

# Studio starten, danach die angezeigte Adresse im Browser öffnen
unsloth studio
```

### macOS

```bash
# Per Installationsskript installieren
curl -fsSL https://unsloth.ai/install.sh | sh

# Studio starten
unsloth studio

# Alternative: als App per Homebrew installieren
# brew install --cask unsloth
```

### Windows

```powershell
# In der PowerShell ausführen: installiert Unsloth
irm https://unsloth.ai/install.ps1 | iex

# Studio starten, danach die angezeigte Adresse im Browser öffnen
unsloth studio
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/unsloth-studio/

[Zurück zur Liste](../README.de.md)

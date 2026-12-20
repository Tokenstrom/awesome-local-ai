# VoiceStudio

**Lokale ElevenLabs-Alternative: Stimmen klonen, Hörbücher erstellen und Videos vertonen, alles auf deinem Rechner**

VoiceStudio bündelt Text zu Sprache, Stimmen klonen und neu entwerfen, Video-Vertonung, Diktat, Transkription und Hörbuch-Erstellung in einer Desktop-App. Laut Projekt werden 646 Sprachen unterstützt, Deutsch inklusive. Die Modelle lädst du im eingebauten Model Manager, der dir auch die Lizenz jedes Modells anzeigt. Die App läuft ohne Konto. Pro- und Cloud-Funktionen sind optional und kosten extra, für die lokale Nutzung brauchst du sie nicht.

- **Niveau:** Einsteiger
- **Hardware:** CPU reicht (langsamer) · NVIDIA-GPU oder Apple Silicon (M-Chip) deutlich schneller
- **Lizenz:** AGPL-3.0 (App), Modelle mit eigenen Lizenzen
- **Links:** [Website](https://voicestudio.sh) · [GitHub](https://github.com/debpalash/VoiceStudio)

## Installation

### Linux

```bash
# Offizielles Installationsskript herunterladen und ausführen
curl -fsSL https://voicestudio.sh/install | sh

# Alternative: .deb-Paket von der Release-Seite herunterladen und installieren
# https://github.com/debpalash/VoiceStudio/releases/latest
sudo apt install ./VoiceStudio-*-linux-x64.deb
```

### macOS

```bash
# Per Homebrew installieren (Apple Silicon, macOS 13.3 oder neuer)
brew tap debpalash/tap
brew trust --cask debpalash/tap/voicestudio
brew install --cask debpalash/tap/voicestudio

# Alternative: Installationsskript mit einem Befehl
curl -fsSL https://voicestudio.sh/install | sh
```

### Windows

```powershell
# In der PowerShell ausführen: lädt VoiceStudio herunter und installiert es
irm https://voicestudio.sh/install.ps1 | iex
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/voicestudio/

[Zurück zur Liste](../README.de.md)

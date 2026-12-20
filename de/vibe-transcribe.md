# Vibe

**Desktop-App, die Audio und Video offline abtippt – mit Untertiteln, Sprechererkennung und Übersetzung.**

Vibe macht aus Aufnahmen, Interviews und Videos Text oder Untertitel (zum Beispiel SRT). Es arbeitet mit Whisper-, Parakeet- und Nemotron-Modellen, verarbeitet ganze Stapel von Dateien und kann auch Systemton und Mikrofon mitschreiben. Alles läuft lokal und auf Wunsch mit GPU-Beschleunigung für NVIDIA, AMD und Intel. Zusammenfassungen gehen optional lokal über Ollama. Du brauchst nur den Installer.

- **Niveau:** Einsteiger
- **Hardware:** CPU reicht · GPU (NVIDIA/AMD/Intel) oder Apple Silicon deutlich schneller
- **Lizenz:** MIT
- **Links:** [Website](https://thewh1teagle.github.io/vibe/) · [GitHub](https://github.com/thewh1teagle/vibe)

## Installation

### Linux

```bash
# Ubuntu/Debian/Mint: .deb-Paket der aktuellen Version laden und installieren
wget https://github.com/thewh1teagle/vibe/releases/download/v3.3.8/vibe_3.3.8_amd64.deb
sudo apt install ./vibe_3.3.8_amd64.deb
# Fedora: stattdessen das RPM-Paket
wget https://github.com/thewh1teagle/vibe/releases/download/v3.3.8/vibe-3.3.8-1.x86_64.rpm
sudo dnf install ./vibe-3.3.8-1.x86_64.rpm
# Danach Vibe aus dem Anwendungsmenü starten und beim ersten Start ein Modell laden
```

### macOS

```bash
# Auf https://github.com/thewh1teagle/vibe/releases/latest die passende DMG laden:
# Apple Silicon: vibe_3.3.8_aarch64.dmg · Intel-Mac: vibe_3.3.8_x64.dmg
# DMG öffnen und Vibe in den Ordner Programme ziehen
```

### Windows

```powershell
# Installer laden und ausführen (PowerShell)
Invoke-WebRequest -Uri https://github.com/thewh1teagle/vibe/releases/download/v3.3.8/vibe_3.3.8_x64-setup.exe -OutFile vibe-setup.exe
.\vibe-setup.exe
# Danach Vibe über das Startmenü öffnen
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/vibe-transcribe/

[Zurück zur Liste](../README.de.md)

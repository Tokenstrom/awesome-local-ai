# Orca

**Desktop-App, die mehrere KI-Coding-Agenten parallel arbeiten lässt – jeder in seinem eigenen Arbeitsbereich.**

Mit Orca startest du mehrere Coding-Agenten gleichzeitig, etwa OpenCode, Continue, Claude Code oder Codex, und behältst sie in einer Oberfläche im Blick. Jeder Agent bekommt einen eigenen Git-Worktree, damit sie sich nicht gegenseitig in die Quere kommen. Orca selbst ist kostenlos (MIT). Die Agenten laufen aber über deine eigenen Zugänge – kostenlos geht das zum Beispiel mit OpenCode und einem lokalen Modell. Eine Begleit-App für iOS und Android gibt es auch.

- **Niveau:** Etwas Erfahrung
- **Hardware:** CPU reicht (die Rechenarbeit machen die Agenten bzw. ihre Modelle)
- **Lizenz:** MIT
- **Links:** [Website](https://orca.dev) · [GitHub](https://github.com/stablyai/orca)

## Installation

### Linux

```bash
# AppImage aus dem offiziellen Release herunterladen
wget https://github.com/stablyai/orca/releases/latest/download/orca-linux.AppImage
# ausführbar machen und starten
chmod +x orca-linux.AppImage
./orca-linux.AppImage

# Alternative für Arch Linux (AUR)
yay -S stably-orca-bin
```

### macOS

```bash
# Installation per Homebrew
brew install --cask stablyai/orca/orca
# später aktualisieren
brew upgrade --cask stablyai/orca/orca

# oder DMG laden: Apple Silicon
# https://github.com/stablyai/orca/releases/latest/download/orca-macos-arm64.dmg
# Intel-Mac
# https://github.com/stablyai/orca/releases/latest/download/orca-macos-x64.dmg
```

### Windows

```powershell
# Installer herunterladen und per Doppelklick ausführen:
# https://github.com/stablyai/orca/releases/latest/download/orca-windows-setup.exe
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/orca-ide/

[Zurück zur Liste](../README.de.md)

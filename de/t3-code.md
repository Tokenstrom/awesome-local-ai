# T3 Code

**Eine Oberfläche für deine Coding-Agenten: Claude Code, Codex, OpenCode und Co. in einem Fenster steuern.**

T3 Code ist eine grafische Oberfläche für KI-Coding-Agenten, die auf deinem Rechner laufen. Es gibt sie als Desktop-App, Web-App und Handy-App. Du brauchst mindestens einen unterstützten Agenten: Kostenlos geht das mit OpenCode, Claude Code, Codex und Cursor setzen dagegen ein eigenes Konto voraus. Statt im Terminal arbeitest du mit Chats, Projekten und Änderungen in einer übersichtlichen Ansicht. Das Projekt ist noch sehr jung, rechne also mit Fehlern.

- **Niveau:** Etwas Erfahrung
- **Hardware:** CPU reicht · die Rechenarbeit übernimmt der angebundene Agent
- **Lizenz:** MIT
- **Links:** [Website](https://t3.codes) · [GitHub](https://github.com/pingdotgg/t3code)

## Installation

### Linux

```bash
# Vorher mindestens einen Agenten einrichten, z. B. OpenCode installieren und dann:
opencode auth login

# T3 Code per Installationsskript installieren
curl -fsSL https://t3.codes/install.sh | sh

# Alternative für Debian/Ubuntu: .deb von den GitHub-Releases laden und dann:
sudo apt install ./T3-Code-*.deb

# Alternative für Arch Linux (AUR)
yay -S t3code-bin

# Server starten und die lokale Web-App öffnen
t3
```

### macOS

```bash
# Vorher mindestens einen Agenten einrichten, z. B. OpenCode installieren und dann:
opencode auth login

# Desktop-App per Homebrew installieren
brew install --cask t3-code

# Alternative: Kommandozeilen-Version per Skript
curl -fsSL https://t3.codes/install.sh | sh

# Server starten und die lokale Web-App öffnen
t3
```

### Windows

```powershell
# Vorher mindestens einen Agenten einrichten, z. B. OpenCode installieren und dann:
opencode auth login

# Desktop-App per winget installieren
winget install T3Tools.T3Code

# Alternative: per scoop
scoop install extras/t3code

# Alternative: Kommandozeilen-Version per PowerShell-Skript
irm https://t3.codes/install.ps1 | iex

# Server starten und die lokale Web-App öffnen
t3
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/t3-code/

[Zurück zur Liste](../README.de.md)

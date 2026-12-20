# OpenClaw

**Persönlicher KI-Agent auf deinem Rechner, den du per Chat-App steuerst und der Aufgaben für dich erledigt**

OpenClaw läuft als Dienst auf deinem eigenen Rechner. Du sprichst über Chat-Apps oder die Weboberfläche mit ihm, und er erledigt Aufgaben: Dateien bearbeiten, Befehle ausführen, recherchieren und sich Dinge merken. Er arbeitet mit Cloud-Modellen über deinen eigenen API-Schlüssel oder mit lokalen Modellen, etwa über Ollama. Der Installer richtet Node.js ein und startet danach direkt die geführte Einrichtung. Wichtig: Der Agent darf weit in dein System eingreifen. Gib ihm also nur die Rechte, die er wirklich braucht, und installiere keine fremden Skills ungeprüft.

- **Niveau:** Etwas Erfahrung
- **Hardware:** CPU reicht mit Cloud-Modell (eigener API-Schlüssel) · für lokale Modelle über Ollama GPU empfohlen
- **Lizenz:** MIT
- **Links:** [Website](https://openclaw.ai) · [GitHub](https://github.com/openclaw/openclaw)

## Installation

### Linux

```bash
# Offizielles Installationsskript: richtet Node.js ein, installiert OpenClaw und startet die Einrichtung
curl -fsSL https://openclaw.ai/install.sh | bash

# Installation prüfen
openclaw --version
openclaw doctor
```

### macOS

```bash
# Offizielles Installationsskript: richtet Node.js ein, installiert OpenClaw und startet die Einrichtung
# (alternativ: .dmg aus den GitHub-Releases)
curl -fsSL https://openclaw.ai/install.sh | bash

# Installation prüfen
openclaw --version
openclaw doctor
```

### Windows

```powershell
# Offizieller PowerShell-Installer (alternativ: Windows-Hub-Installer aus den GitHub-Releases)
iwr -useb https://openclaw.ai/install.ps1 | iex

# Installation prüfen
openclaw --version
openclaw doctor
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/openclaw/

[Zurück zur Liste](../README.de.md)

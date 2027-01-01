# goose

**Freier KI-Agent für Desktop und Terminal, der Code schreibt, ausführt und testet – auch mit lokalen Modellen.**

goose erledigt Programmier- und Alltagsaufgaben selbstständig: Er schreibt und ändert Dateien, führt Befehle aus und testet das Ergebnis. In der Desktop-App wählst du beim ersten Start „Use a Local Model“ – dann läuft das Modell direkt auf deinem Rechner, ohne API-Schlüssel und Konto. Alternativ verbindest du einen von über 85 Anbietern; dort können Kosten anfallen.

- **Niveau:** Einsteiger
- **Hardware:** Mit Cloud-Anbieter reicht jeder PC · lokale Modelle: je nach Modellgröße viel RAM oder eine GPU
- **Lizenz:** Apache-2.0
- **Links:** [Website](https://goose-docs.ai) · [GitHub](https://github.com/aaif-goose/goose)

## Installation

### Linux

```bash
# Terminal-Version installieren
curl -fsSL https://github.com/aaif-goose/goose/releases/download/stable/download_cli.sh | bash

# Anbieter und Modell einrichten
goose configure

# Desktop-App (bietet „Use a Local Model“): .deb oder .rpm von der Installationsseite laden, dann
# Debian/Ubuntu (Dateiname anpassen):
# sudo dpkg -i (filename).deb
# Fedora/RHEL (Dateiname anpassen):
# sudo dnf install (filename).rpm
```

### macOS

```bash
# Desktop-App über Homebrew installieren
brew install --cask block-goose

# Danach goose öffnen und „Use a Local Model“ wählen

# Optional: Terminal-Version installieren und einrichten
brew install block-goose-cli
goose configure
```

### Windows

```powershell
# Desktop-App: Goose-win32-x64-setup.exe von der Installationsseite laden und starten,
# danach „Use a Local Model“ wählen

# Optional: Terminal-Version in PowerShell installieren
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/aaif-goose/goose/main/download_cli.ps1" -OutFile "download_cli.ps1"
.\download_cli.ps1

# Anbieter und Modell einrichten
goose configure
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/goose/

[Zurück zur Liste](../README.de.md)

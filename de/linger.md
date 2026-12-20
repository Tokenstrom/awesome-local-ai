# Linger

**Persönlicher KI-Agent mit Gedächtnis, der lokal läuft und große Modelle auf normaler Hardware nutzt.**

Linger ist ein Desktop-Agent, der Aufgaben in Agenten-Teams verteilt, sich in einem Wissens-Wiki Dinge merkt und von sich aus nachhakt. Er kann außerdem Desktop und Browser steuern. Ein mitgeliefertes Installationsskript wählt passend zu deiner Hardware ein lokales Modell aus. Laut Entwicklern läuft so sogar ein 125B-Modell auf einer 12-GB-Grafikkarte mit 64 GB Arbeitsspeicher.

- **Niveau:** Etwas Erfahrung
- **Hardware:** Mac mit Apple Silicon ab 16 GB · Windows/Linux x64, NVIDIA ab 8 GB VRAM + 32 GB RAM empfohlen
- **Lizenz:** Linger Open Source License (Apache 2.0 mit Zusatzbedingungen)
- **Links:** [GitHub](https://github.com/simplexai-labs/linger)

## Installation

### Linux

```bash
# 1. Desktop-App (x64, glibc 2.35 oder neuer) von der Release-Seite laden und entpacken:
#    https://github.com/simplexai-labs/linger/releases  -> Linger-<version>-linux-x64.tar.gz

# 2. Lokale Modelle einrichten (auf dem Rechner, der die Modelle ausführen soll)
git clone https://github.com/simplexai-labs/linger.git
cd linger
./scripts/install/install.sh
```

### macOS

```bash
# 1. Linger-<version>-macos-arm64.dmg von der Release-Seite laden (Apple Silicon, ab macOS 14):
#    https://github.com/simplexai-labs/linger/releases
# 2. Linger in "Programme" ziehen. Die App ist noch nicht signiert, deshalb die Sperre aufheben:
xattr -dr com.apple.quarantine /Applications/Linger.app
# Meldet das Terminal "Operation not permitted", aktiviere es unter
# Systemeinstellungen › Datenschutz & Sicherheit › App-Verwaltung und versuch es noch mal.

# 3. Lokale Modelle einrichten
git clone https://github.com/simplexai-labs/linger.git
cd linger
./scripts/install/install.sh
```

### Windows

```powershell
# 1. Linger-<version>-windows-x64-setup.exe (oder die portable .zip) von der Release-Seite laden und installieren:
#    https://github.com/simplexai-labs/linger/releases

# 2. Lokale Modelle einrichten (in einer PowerShell OHNE Administratorrechte)
git clone https://github.com/simplexai-labs/linger.git
cd linger
powershell -ExecutionPolicy Bypass -File .\scripts\install\install.ps1
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/linger/

[Zurück zur Liste](../README.de.md)

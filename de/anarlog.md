# Anarlog

**KI-Notizblock für Besprechungen: nimmt auf, tippt ab und fasst zusammen – ohne Bot im Meeting.**

Anarlog nimmt Besprechungen direkt an deinem Rechner auf, wandelt sie in Text um und speichert alles in einer lokalen Datenbank – ohne Konto. Live-Mitschrift auf dem Gerät gibt es nur auf Macs mit Apple Silicon; unter Windows und Linux (beide Beta) tippt Whisper die Aufnahme danach ab. Für lokale Zusammenfassungen verbindest du Ollama oder LM Studio; Cloud-Funktionen (Anarlog Pro) sind optional.

- **Niveau:** Einsteiger
- **Hardware:** Mac ab macOS 15 (live nur mit Apple Silicon) · Windows/Linux: x64-CPU mit AVX2
- **Lizenz:** MIT (Enterprise-Teile kommerziell)
- **Links:** [Website](https://anarlog.so) · [GitHub](https://github.com/fastrepl/anarlog)

## Installation

### Linux

```bash
# Debian/Ubuntu (Beta): Schlüssel der Paketquelle einrichten
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://anarlog.so/apt/anarlog-archive-keyring.asc \
  | sudo tee /etc/apt/keyrings/anarlog.asc > /dev/null
sudo chmod a+r /etc/apt/keyrings/anarlog.asc

# Paketquelle eintragen
sudo tee /etc/apt/sources.list.d/anarlog.sources > /dev/null <<'EOF'
Types: deb
URIs: https://anarlog.so/apt
Suites: stable
Components: main
Signed-By: /etc/apt/keyrings/anarlog.asc
EOF

# Installieren
sudo apt update && sudo apt install anarlog

# Andere Distributionen: AppImage von https://anarlog.so/download laden, dann:
# chmod +x ./anarlog-*.AppImage
# ./anarlog-*.AppImage
```

### macOS

```bash
# Benötigt macOS 15 oder neuer und Homebrew
brew install --cask anarlog

# Alternative ohne Homebrew: DMG von https://anarlog.so/download laden
# und Anarlog in den Ordner "Programme" ziehen
```

### Windows

```powershell
# Kein Befehl nötig (Beta, 64-Bit-Windows)
# 1. Installer (EXE) laden: https://anarlog.so/download
#    oder über den Microsoft Store: https://apps.microsoft.com/detail/XPDLN196NKSW10
# 2. Installer starten und den Schritten folgen
# 3. Anarlog öffnen und Zugriff auf Mikrofon und Systemton erlauben
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/anarlog/

[Zurück zur Liste](../README.de.md)

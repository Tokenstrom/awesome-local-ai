# Magnitude

**Lokale KI-App, die große Sprachmodelle auf GPU, Arbeitsspeicher und SSD verteilt – auch ohne Profi-Hardware**

Magnitude ist eine Desktop-App mit eigener Rust-Engine. Sie lagert die Gewichte großer Modelle gestaffelt aus: Was oft gebraucht wird, bleibt im Grafikspeicher, der Rest liegt im Arbeitsspeicher oder auf der SSD. Beim ersten Start prüft sie deinen Rechner, schlägt passende Modelle vor, lädt sie mit einem Klick herunter und öffnet direkt den Chat. Coding-Agenten wie OpenCode oder Codex kannst du mit einem Klick verbinden, andere Programme über eine OpenAI-kompatible Schnittstelle.

- **Niveau:** Einsteiger
- **Hardware:** CPU reicht · Apple Silicon, NVIDIA, AMD oder Intel GPU deutlich schneller · schnelle NVMe-SSD hilft bei großen Modellen
- **Lizenz:** Apache-2.0
- **Links:** [Website](https://magnitude.dev) · [GitHub](https://github.com/magnitudedev/magnitude)

## Installation

### Linux

```bash
# Desktop-App per Installationsskript (erkennt Architektur und Paketformat selbst, braucht curl und openssl)
curl -fsSL https://magnitude.dev/install.sh | sh -s -- --desktop

# Alternativ: heruntergeladenes Paket installieren (Dateiname ggf. anpassen)
# Ubuntu/Debian:
sudo apt update
sudo apt install ./magnitude-desktop.deb
# Fedora/Red Hat:
sudo dnf install ./magnitude-desktop.rpm
# Arch:
sudo pacman -U ./magnitude-desktop.pkg.tar.zst

# Danach Magnitude im Anwendungsmenü öffnen
```

### macOS

```bash
# Desktop-App installieren (Apple Silicon oder Intel, ab macOS 15 Sequoia)
curl -fsSL https://magnitude.dev/install.sh | sh -s -- --desktop

# Danach Magnitude aus dem Programme-Ordner starten
```

### Windows

```powershell
# Desktop-App in PowerShell installieren
& ([scriptblock]::Create((irm https://magnitude.dev/install.ps1))) -Desktop

# Danach Magnitude über das Startmenü öffnen
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/magnitude/

[Zurück zur Liste](../README.de.md)

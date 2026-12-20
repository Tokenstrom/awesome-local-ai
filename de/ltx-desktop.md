# LTX Desktop

**Open-Source-App von Lightricks: Videos mit Ton per LTX-2.5 lokal erzeugen und gleich im Editor schneiden.**

LTX Desktop ist die offizielle Desktop-App für die offenen LTX-Videomodelle. Standardmodell ist LTX 2.5 Fast, es erzeugt Clips mit passendem Ton. Du installierst die App per Installer, meldest dich beim ersten Start bei Hugging Face an (die 2.5-Gewichte sind freigabepflichtig) und lädst das Modell herunter. Cloud-Funktionen sind optional: Im lokalen Modus bleiben alle Daten auf deinem Rechner.

- **Niveau:** Etwas Erfahrung
- **Hardware:** NVIDIA-GPU mit CUDA ab 24 GB VRAM (32 GB empfohlen), 32 GB RAM, 100 GB+ freier Speicher · Mac: Apple Silicon ab macOS 26, für volle lokale Erzeugung 48 GB+ RAM
- **Lizenz:** Apache-2.0 (App); Modellgewichte unter eigener LTX-Community-Lizenz
- **Links:** [Website](https://ltx.io) · [GitHub](https://github.com/Lightricks/LTX-Desktop)

## Installation

### Linux

```bash
# 1. Von https://github.com/Lightricks/LTX-Desktop/releases/latest herunterladen:
#    x64: LTX-Desktop-x86_64.AppImage oder LTX-Desktop-amd64.deb
#    ARM: LTX-Desktop-arm64.AppImage oder LTX-Desktop-arm64.deb
# 2. Starten. Im Setup-Bildschirm bei Hugging Face anmelden und das Modell (LTX 2.5 Fast) herunterladen
# Voraussetzung: Ubuntu 22.04+ o. ä. mit NVIDIA-Treiber
```

### macOS

```bash
# 1. LTX-Desktop-arm64.dmg von https://github.com/Lightricks/LTX-Desktop/releases/latest herunterladen
# 2. App installieren und starten, im Setup bei Hugging Face anmelden und das Modell laden
# Hinweis: Lokal erst ab macOS 26 und Apple Silicon; mit 32 GB nur 540p/5 s, unter 24 GB nur über die (kostenpflichtige) API
```

### Windows

```powershell
# 1. LTX-Desktop-Setup.exe von https://github.com/Lightricks/LTX-Desktop/releases/latest herunterladen
# 2. Installieren und starten
# 3. Im Setup-Bildschirm bei Hugging Face anmelden und das Modell (LTX 2.5 Fast) herunterladen
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/ltx-desktop/

[Zurück zur Liste](../README.de.md)

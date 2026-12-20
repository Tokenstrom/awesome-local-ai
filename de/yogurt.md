# Yogurt

**Desktop-App, die Videocalls lokal aufnimmt, abtippt und zusammenfasst, ohne Cloud und ohne Abo.**

Yogurt nimmt Meetings aus Zoom, Teams oder Meet auf, schreibt sie live mit (99 Sprachen, also auch Deutsch) und erstellt danach eine Zusammenfassung. Spracherkennung und Sprachmodell laufen komplett auf deinem Rechner. Du kannst alte Meetings durchsuchen, Fragen über mehrere Besprechungen hinweg stellen und Notizen als Markdown exportieren. Beim ersten Start lädt die App ein Notizmodell (ca. 5 GB) und danach ein größeres (14 GB oder mehr).

- **Niveau:** Einsteiger
- **Hardware:** mind. 8 GB RAM · Mac nur mit Apple Silicon (macOS 14.4+) · ca. 20 GB freier Speicher für die Modelle
- **Lizenz:** MIT
- **Links:** [Website](https://yogurt.so) · [GitHub](https://github.com/FrigadeHQ/yogurt)

## Installation

### Linux

```bash
# AppImage herunterladen (x64, Ubuntu 22.04 oder neuer)
wget https://github.com/FrigadeHQ/yogurt/releases/latest/download/Yogurt-linux-x86_64.AppImage
# ausführbar machen und starten
chmod +x Yogurt-linux-x86_64.AppImage
./Yogurt-linux-x86_64.AppImage
```

### macOS

```bash
# DMG für Apple Silicon (macOS 14.4+) herunterladen und öffnen
curl -LO https://github.com/FrigadeHQ/yogurt/releases/latest/download/Yogurt-mac-arm64.dmg
open Yogurt-mac-arm64.dmg
# danach Yogurt in den Programme-Ordner ziehen
```

### Windows

```powershell
# Installer herunterladen (Windows 10 Version 2004+, x64) und starten
Invoke-WebRequest -Uri https://github.com/FrigadeHQ/yogurt/releases/latest/download/Yogurt-windows-x64.exe -OutFile Yogurt-windows-x64.exe
.\Yogurt-windows-x64.exe
# Falls SmartScreen warnt: auf „Weitere Informationen“ und dann „Trotzdem ausführen“ klicken
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/yogurt/

[Zurück zur Liste](../README.de.md)

# Hob

**Desktop-App für lokale KI: wählt selbst das passende Modell, chattet offline und arbeitet mit PDFs und Dateien.**

Hob prüft beim ersten Start Arbeitsspeicher und Grafikkarte, lädt dann ein passendes offenes Modell (z. B. Gemma, Qwen oder gpt-oss) und richtet alles von selbst ein. Danach chattest du offline, lässt Dokumente zusammenfassen, PDFs ausfüllen, Bilder analysieren oder Tabellen per Code in einer Sandbox auswerten. Ordner gibst du gezielt frei, und vor jeder Dateiänderung fragt Hob nach. Du brauchst kein Konto und es gibt keine Telemetrie.

- **Niveau:** Einsteiger
- **Hardware:** ab 8 GB RAM (16 GB empfohlen, 32 GB+ für die besten Modelle) · 10–25 GB freier Speicher · Mac nur mit Apple-Chip
- **Lizenz:** MIT
- **Links:** [Website](https://hob.chat) · [GitHub](https://github.com/FrigadeHQ/hob)

## Installation

### Linux

```bash
# AppImage laut README herunterladen
wget https://github.com/FrigadeHQ/hob/releases/latest/download/Hob-linux-x86_64.AppImage
# ausführbar machen und starten
chmod +x Hob-linux-x86_64.AppImage
./Hob-linux-x86_64.AppImage
```

### macOS

```bash
# DMG für Macs mit Apple-Chip herunterladen und öffnen, dann Hob in den Programme-Ordner ziehen
curl -LO https://github.com/FrigadeHQ/hob/releases/latest/download/Hob-mac-arm64.dmg
open Hob-mac-arm64.dmg
```

### Windows

```powershell
# Installer herunterladen und starten
# (bei der SmartScreen-Warnung auf „Weitere Informationen“ → „Trotzdem ausführen“ klicken)
Invoke-WebRequest -Uri https://github.com/FrigadeHQ/hob/releases/latest/download/Hob-windows-x64.exe -OutFile Hob-windows-x64.exe
.\Hob-windows-x64.exe
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/hob/

[Zurück zur Liste](../README.de.md)

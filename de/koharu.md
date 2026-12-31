# Koharu

**Manga-Übersetzer für den Desktop: erkennt Text, entfernt ihn aus dem Bild und setzt die Übersetzung ein.**

Koharu liest japanische, chinesische, koreanische und englische Manga-Seiten, entfernt den Originaltext per KI aus dem Bild und setzt die Übersetzung in die Sprechblasen. Das läuft mit lokalen Modellen auf deiner Grafikkarte, auf Wunsch auch über Online-Anbieter. Ergebnisse exportierst du als Bild, PDF, CBZ oder PSD mit Ebenen; wie gut Deutsch als Zielsprache klappt, hängt vom Modell ab und ist in der Anleitung nicht beschrieben.

- **Niveau:** Etwas Erfahrung
- **Hardware:** GPU nötig: NVIDIA ab Turing (Treiber R580+), AMD per ROCm oder Apple Silicon · Vulkan geht auch, aber langsamer
- **Lizenz:** MIT oder Apache-2.0 (wahlweise)
- **Links:** [Website](https://koharu.rs) · [GitHub](https://github.com/koharu-rs/koharu)

## Installation

### Linux

```bash
# 1. Paket für deinen Prozessor (x86-64 oder ARM64) herunterladen:
#    https://github.com/koharu-rs/koharu/releases/latest
# 2. Das .deb oder .rpm mit deiner Paketverwaltung installieren
# Andere Distributionen: das AppImage nehmen (GTK 4 muss installiert sein)
# 3. Beim ersten Start offen lassen, bis die Modelle geladen sind
```

### macOS

```bash
# Nur Apple Silicon, ab macOS 26
brew install --cask koharu
# Beim ersten Start offen lassen, bis die Modelle geladen sind
```

### Windows

```powershell
# Installation per WinGet
winget install --id mayocream.koharu
# Alternative: -setup.exe oder .msi von der Release-Seite
# Beim ersten Start offen lassen, bis die Modelle geladen sind
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/koharu/

[Zurück zur Liste](../README.de.md)

# AutoClip

**Macht aus langen Podcasts, Interviews und Vorträgen per Link fertige Kurzclips mit Untertiteln.**

Du fügst einen Videolink ein, wählst die Plattform (TikTok, Reels, YouTube Shorts …) und bekommst bis zu zehn bewertete Clips. Dazu gibt es Untertitel, Vorschaubild, Titel, Beschreibung und Hashtags. Schnitt und Rendering laufen auf deinem Rechner. Die Untertitel kann Whisper lokal erstellen, und für die Analyse reicht auf Wunsch ein lokales Modell über Ollama oder LM Studio statt eines Cloud-Schlüssels. Für macOS (Apple Silicon) und Windows gibt es fertige Installer, auf Linux läuft es per Docker.

- **Niveau:** Einsteiger
- **Hardware:** CPU reicht · GPU beschleunigt Transkription und lokale Modelle
- **Lizenz:** MIT
- **Links:** [GitHub](https://github.com/zhouxiaoka/autoclip)

## Installation

### Linux

```bash
# Kein Desktop-Paket für Linux – Start per Docker (Docker mit Compose v2 nötig)
git clone https://github.com/zhouxiaoka/autoclip.git
cd autoclip
cp env.example .env
mkdir -p data logs uploads
docker compose up -d --build
# Danach im Browser öffnen: http://localhost:3000

# Nur falls Rechte-Fehler bei den Ordnern auftreten:
docker compose run --rm --no-deps --user root --entrypoint sh autoclip -c 'chown -R autoclip:autoclip /app/data /app/logs /app/uploads'
docker compose up -d
```

### macOS

```bash
# Apple Silicon: .dmg aus dem neuesten Release laden und installieren
# https://github.com/zhouxiaoka/autoclip/releases/latest
# Falls Gatekeeper blockiert: Systemeinstellungen → Datenschutz & Sicherheit → „Trotzdem öffnen“

# Intel-Macs: per Docker starten
git clone https://github.com/zhouxiaoka/autoclip.git
cd autoclip
cp env.example .env
mkdir -p data logs uploads
docker compose up -d --build
# Danach im Browser öffnen: http://localhost:3000
```

### Windows

```powershell
# Windows 10/11 (x64): die Datei „-setup.exe“ aus dem neuesten Release laden und ausführen
# https://github.com/zhouxiaoka/autoclip/releases/latest
# Bei SmartScreen: „Weitere Informationen“ → „Trotzdem ausführen“
# Python und FFmpeg sind im Installer schon enthalten
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/autoclip/

[Zurück zur Liste](../README.de.md)

# DeepTutor

**Persönlicher KI-Nachhilfelehrer: erklärt Stoff, macht Quizze und lernt mit deinen eigenen Unterlagen.**

DeepTutor ist eine Open-Source-Lernumgebung mit KI. Sie erklärt im Chat, erstellt Quizze und Lernpfade, löst Aufgaben Schritt für Schritt und baut aus deinen PDFs und Notizen eine Wissensbasis, auf die sich die Antworten stützen. Du brauchst ein Sprachmodell: entweder lokal über LM Studio, llama.cpp oder Lemonade, oder einen API-Schlüssel. Besonders ist das einsehbare Gedächtnis, mit dem der Tutor deinen Lernstand über mehrere Sitzungen hinweg verfolgt.

- **Niveau:** Etwas Erfahrung
- **Hardware:** CPU reicht für die App · für lokale Modelle GPU ab 8 GB VRAM oder Apple Silicon empfohlen
- **Lizenz:** Apache-2.0
- **Links:** [Website](https://github.com/HKUDS/DeepTutor) · [GitHub](https://github.com/HKUDS/DeepTutor)

## Installation

### Linux

```bash
# Für Linux gibt es keine Desktop-App, am einfachsten startest du DeepTutor mit Docker:
docker run --rm --name deeptutor \
  -p 127.0.0.1:3782:3782 \
  -v deeptutor-data:/app/data \
  ghcr.io/hkuds/deeptutor:latest
# Danach im Browser öffnen: http://127.0.0.1:3782

# Alternativ über PyPI (braucht Python 3.11–3.14 und Node.js 20.9+):
mkdir -p my-deeptutor && cd my-deeptutor
python -m pip install -U "deeptutor[full]"
deeptutor init      # Einrichtung, z. B. welches Modell du nutzen willst
deeptutor start     # startet die Web-Oberfläche
```

### macOS

```bash
# Am einfachsten: die Desktop-App (Vorschauversion) herunterladen
# https://github.com/HKUDS/DeepTutor/releases/latest
# DMG für Apple Silicon oder Intel öffnen und „Open DeepTutor“ in den Programme-Ordner ziehen

# Alternativ über PyPI (braucht Python 3.11–3.14 und Node.js 20.9+):
mkdir -p my-deeptutor && cd my-deeptutor
python -m pip install -U "deeptutor[full]"
deeptutor init      # Einrichtung, z. B. welches Modell du nutzen willst
deeptutor start     # startet die Web-Oberfläche
```

### Windows

```powershell
# Am einfachsten: die Desktop-App (Vorschauversion) herunterladen
# https://github.com/HKUDS/DeepTutor/releases/latest
# Setup-.exe ausführen oder die portable ZIP entpacken und „Open DeepTutor.exe“ starten
# Hinweis: Die Builds sind nicht signiert, SmartScreen kann deshalb warnen

# Alternativ über PyPI in PowerShell (braucht Python 3.11–3.14 und Node.js 20.9+):
mkdir my-deeptutor; cd my-deeptutor
python -m pip install -U "deeptutor[full]"
deeptutor init      # Einrichtung, z. B. welches Modell du nutzen willst
deeptutor start     # startet die Web-Oberfläche
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/deeptutor/

[Zurück zur Liste](../README.de.md)

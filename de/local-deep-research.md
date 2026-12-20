# Local Deep Research

**Deine eigene „Deep Research“-KI: durchsucht Web und Dokumente und schreibt Berichte mit Quellen – lokal.**

Local Deep Research zerlegt deine Frage in Teilfragen, durchsucht dafür das Web (z. B. über SearXNG), wissenschaftliche Quellen und deine eigenen Dokumente und schreibt daraus einen zusammenhängenden Bericht mit Quellenangaben. Als Sprachmodell nutzt es Ollama oder einen anderen OpenAI-kompatiblen Dienst, deshalb kann alles komplett auf deinem Rechner laufen. Bedient wird es über eine Weboberfläche im Browser (http://localhost:5000). Am einfachsten startest du es mit Docker Compose.

- **Niveau:** Etwas Erfahrung
- **Hardware:** CPU reicht (langsam) · GPU ab 12–16 GB VRAM für Modelle wie gpt-oss:20b empfohlen
- **Lizenz:** MIT
- **Links:** [GitHub](https://github.com/LearningCircuit/local-deep-research)

## Installation

### Linux

```bash
# Voraussetzung: Docker mit Docker Compose ist installiert
# Compose-Datei herunterladen und alles starten (nur CPU)
curl -O https://raw.githubusercontent.com/LearningCircuit/local-deep-research/main/docker-compose.yml && docker compose up -d

# Alternativ mit NVIDIA-Grafikkarte:
curl -O https://raw.githubusercontent.com/LearningCircuit/local-deep-research/main/docker-compose.yml && \
curl -O https://raw.githubusercontent.com/LearningCircuit/local-deep-research/main/docker-compose.gpu.override.yml && \
docker compose -f docker-compose.yml -f docker-compose.gpu.override.yml up -d

# Etwa 30 Sekunden warten, dann im Browser öffnen: http://localhost:5000
```

### macOS

```bash
# Voraussetzung: Docker Desktop ist installiert und gestartet
# Compose-Datei herunterladen und alles starten (nur CPU)
curl -O https://raw.githubusercontent.com/LearningCircuit/local-deep-research/main/docker-compose.yml && docker compose up -d

# Etwa 30 Sekunden warten, dann im Browser öffnen: http://localhost:5000
```

### Windows

```powershell
# Variante per pip (Python muss installiert sein)
# Wichtig: Ollama und SearXNG müssen zusätzlich laufen (siehe docs/install-pip.md im Repo)
pip install local-deep-research
python -m local_deep_research.web.app

# Danach im Browser öffnen: http://localhost:5000
# Hinweis: Für den PDF-Export brauchst du unter Windows zusätzlich Pango.
# Alternativ geht auch Docker Desktop mit der docker-compose.yml aus der Anleitung.
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/local-deep-research/

[Zurück zur Liste](../README.de.md)

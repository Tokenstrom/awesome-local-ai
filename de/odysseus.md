# Odysseus

**Selbst gehosteter KI-Arbeitsplatz mit Chat, Agenten, Recherche, Dokumenten, E-Mail und Notizen.**

Odysseus ist PewDiePies quelloffene Alternative zu ChatGPT-Abos. Du chattest mit lokalen Modellen oder über eigene API-Schlüssel, lässt Agenten mehrstufig im Web recherchieren und vergleichst Modelle blind nebeneinander. Dazu kommen ein Dokumenten-Editor, ein E-Mail-Postfach mit Zusammenfassungen sowie Notizen, Aufgaben und Kalender. Das „Cookbook“ empfiehlt dir passende Modelle für deine Hardware und lädt sie herunter. Alle Daten bleiben auf deinem Rechner.

- **Niveau:** Etwas Erfahrung
- **Hardware:** CPU reicht für kleine Modelle · GPU (NVIDIA/AMD) deutlich schneller
- **Lizenz:** AGPL-3.0-or-later
- **Links:** [GitHub](https://github.com/odysseus-dev/odysseus)

## Installation

### Linux

```bash
# Variante 1: Docker (empfohlen)
git clone https://github.com/odysseus-dev/odysseus.git
cd odysseus
cp .env.example .env       # optional
docker compose up -d --build
# Admin-Passwort aus den Logs holen:
docker compose logs odysseus
# Danach den Browser öffnen (die Adresse steht in der README bzw. in der Setup-Anleitung)

# Variante 2: nativ (Python 3.11+ nötig, für das Cookbook zusätzlich tmux)
git clone https://github.com/odysseus-dev/odysseus.git
cd odysseus
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python setup.py
python -m uvicorn app:app --host 127.0.0.1 --port 7000
# Danach im Browser öffnen: http://localhost:7000
```

### macOS

```bash
# Kurzweg: das Skript installiert die Abhängigkeiten per Homebrew und startet alles
git clone https://github.com/odysseus-dev/odysseus.git
cd odysseus
./start-macos.sh
# Danach im Browser öffnen: http://127.0.0.1:7860
# Hinweis: In Docker kann der Mac die Metal-GPU nicht nutzen, deshalb ist der native Start besser
```

### Windows

```powershell
# Python 3.11+ nötig; Git für Windows empfohlen (für Cookbook-Downloads und das Agenten-Terminal)
git clone https://github.com/odysseus-dev/odysseus.git
cd odysseus
# Startskript (kannst du beliebig oft ausführen)
powershell -ExecutionPolicy Bypass -File .\launch-windows.ps1
# Danach http://localhost:7000 öffnen und mit dem erzeugten Admin-Passwort anmelden
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/odysseus/

[Zurück zur Liste](../README.de.md)

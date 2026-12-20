# MinerU

**Wandelt komplizierte PDFs mit Tabellen, Formeln und Spalten in sauberes Markdown um, lokal und mit Weboberfläche.**

MinerU liest PDFs und Office-Dateien aus und macht daraus gut strukturiertes Markdown, das du direkt an ein Sprachmodell weitergeben kannst. Tabellen, Formeln, Fußnoten und mehrspaltige Layouts bleiben dabei erhalten. Mit `mineru-kit webui` startet eine Weboberfläche im Browser, in der du PDF und Ergebnis nebeneinander siehst. Die einfache Stufe läuft schon auf einem normalen Prozessor, du brauchst nur Python 3.11 bis 3.14.

- **Niveau:** Etwas Erfahrung
- **Hardware:** CPU reicht (ab 2 GB RAM, Stufe basic) · für Stufe standard 8 GB RAM, GPU/Apple Silicon schneller
- **Lizenz:** MinerU Open Source License (Apache 2.0 mit Zusatzbedingungen)
- **Links:** [GitHub](https://github.com/opendatalab/MinerU)

## Installation

### Linux

```bash
# uv installieren und eine Python-3.12-Umgebung anlegen
pip install uv
uv venv .mineru --python 3.12
# Umgebung aktivieren
source .mineru/bin/activate
# MinerU installieren
uv pip install -U "mineru>=4.0,<5"
# Ein PDF direkt in Markdown umwandeln
mineru-kit parse document.pdf -o document.md --tier standard
# Oder die Weboberfläche im Browser starten
mineru-kit webui
```

### macOS

```bash
# uv installieren und eine Python-3.12-Umgebung anlegen
pip install uv
uv venv .mineru --python 3.12
# Umgebung aktivieren
source .mineru/bin/activate
# MinerU installieren
uv pip install -U "mineru>=4.0,<5"
# Ein PDF direkt in Markdown umwandeln
mineru-kit parse document.pdf -o document.md --tier standard
# Oder die Weboberfläche im Browser starten
mineru-kit webui
```

### Windows

```powershell
# uv installieren und eine Python-3.12-Umgebung anlegen
pip install uv
uv venv .mineru --python 3.12
# Umgebung aktivieren (PowerShell)
.\.mineru\Scripts\Activate.ps1
# MinerU installieren
uv pip install -U "mineru>=4.0,<5"
# Ein PDF direkt in Markdown umwandeln
mineru-kit parse document.pdf -o document.md --tier standard
# Oder die Weboberfläche im Browser starten
mineru-kit webui
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/mineru/

[Zurück zur Liste](../README.de.md)

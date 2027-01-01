# VoxCPM2

**Stimmen klonen oder per Beschreibung erfinden – in 30 Sprachen, auch Deutsch, mit Oberfläche im Browser.**

VoxCPM2 liest Texte mit natürlicher Stimme in 48-kHz-Qualität vor. Du beschreibst die gewünschte Stimme einfach in Worten oder klonst eine aus einer kurzen Aufnahme – bitte nur mit Einverständnis der Person. Du brauchst Python 3.10 bis 3.12 und Git; die Oberfläche läuft lokal im Browser, das Modell mit mehreren GB kommt beim ersten Start dazu.

- **Niveau:** Etwas Erfahrung
- **Hardware:** NVIDIA-GPU mit ca. 8 GB VRAM empfohlen · Apple Silicon möglich · CPU geht, ist aber langsam
- **Lizenz:** Apache-2.0
- **Links:** [Website](https://voxcpm.readthedocs.io) · [GitHub](https://github.com/OpenBMB/VoxCPM) · [Hugging Face](https://huggingface.co/openbmb/VoxCPM2)

## Installation

### Linux

```bash
# Projekt herunterladen
git clone https://github.com/OpenBMB/VoxCPM.git
cd VoxCPM

# Installieren (Python 3.10 bis 3.12)
pip install -e .

# Oberfläche starten, dann http://localhost:8808 im Browser öffnen
python app.py --port 8808
```

### macOS

```bash
# Projekt herunterladen
git clone https://github.com/OpenBMB/VoxCPM.git
cd VoxCPM

# Installieren (Python 3.10 bis 3.12)
pip install -e .

# Oberfläche starten, dann http://localhost:8808 im Browser öffnen
python app.py --port 8808

# Bei Fehlern auf Apple Silicon stattdessen auf der CPU starten:
# python app.py --device cpu
```

### Windows

```powershell
# Vorher FFmpeg installieren und zum PATH hinzufügen (laut offizieller FAQ nötig)

# Projekt herunterladen
git clone https://github.com/OpenBMB/VoxCPM.git
cd VoxCPM

# Installieren (Python 3.10 bis 3.12)
pip install -e .

# Oberfläche starten, dann http://localhost:8808 im Browser öffnen
python app.py --port 8808

# Bei Triton-Fehlern hilft die offizielle FAQ:
# https://voxcpm.readthedocs.io/en/latest/faq.html
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/voxcpm/

[Zurück zur Liste](../README.de.md)

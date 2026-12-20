# noScribe

**Tippt Interviews und Gespräche offline ab, erkennt Sprecher und bringt einen eigenen Korrektur-Editor mit.**

noScribe macht aus Audio- und Videodateien Text. Die Arbeit erledigt Whisper (faster-whisper), und die Erkennung, wer gerade spricht, läuft ebenfalls auf deinem eigenen Rechner. Gebaut hat es ein Sozialwissenschaftler für die Interviewforschung, deshalb klappt es gut mit Deutsch. Mit dem mitgelieferten noScribeEdit hörst du das Transkript nach und korrigierst es. Das Installationspaket enthält die KI-Modelle bereits, deshalb ist es rund 3 GB groß.

- **Niveau:** Einsteiger
- **Hardware:** CPU reicht · NVIDIA-GPU (RTX 20xx+, ab 6 GB VRAM) deutlich schneller · Mac: Apple Silicon, ab macOS 14
- **Lizenz:** GPL-3.0
- **Links:** [Website](https://noscribe.de) · [GitHub](https://github.com/kaixxx/noScribe)

## Installation

### Linux

```bash
# CPU-Version herunterladen: https://drive.switch.ch/index.php/s/BDC3gjBimW2Pj2p
# (für NVIDIA-GPUs die CUDA-Version: https://drive.switch.ch/index.php/s/S53bWsBwmyBtdEz)
# Archiv entpacken (bei der CUDA-Version den passenden Dateinamen nehmen)
tar -xzvf noScribe_cpu_linux_amd64.tar.gz
# In den entpackten Ordner wechseln und starten
cd noScribe*
./noScribe
```

### macOS

```bash
# Version für Apple Silicon (M-Chips) herunterladen:
# https://drive.switch.ch/index.php/s/otF4MedAW6ymY4R
# DMG öffnen und noScribe sowie noScribeEdit in den Programme-Ordner ziehen
# Danach beide Apps aus dem Programme-Ordner starten
# Hinweis: Für Intel-Macs gibt es nur noch die ältere Version 0.6
```

### Windows

```powershell
# Standard-Version herunterladen: https://drive.switch.ch/index.php/s/KLcsdKDygXaQdXp
# (mit NVIDIA-GPU und CUDA-Toolkit: https://drive.switch.ch/index.php/s/sEd9ks6yCqQ3xEr)
# Installationsdatei starten (das kann ein paar Minuten dauern)
# Warnt SmartScreen vor einem unbekannten Herausgeber: "Weitere Informationen" > "Trotzdem ausführen"
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/noscribe/

[Zurück zur Liste](../README.de.md)

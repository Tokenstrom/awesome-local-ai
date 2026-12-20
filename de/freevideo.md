# FreeVideo

**Erzeugt mit MiniMax H3 KI-Videoclips auf deinem eigenen Rechner, schon ab 8 GB Grafikspeicher.**

FreeVideo ist ein Starter für das Videomodell MiniMax H3, das in einer schnellen 8-Schritt-Version läuft. Der Installer richtet ComfyUI, die nötigen Erweiterungen und die Modelle automatisch ein und öffnet danach eine Oberfläche im Browser. Unter Windows reicht ein Doppelklick auf eine .exe-Datei, für Linux gibt es ein AppImage und für Apple-Silicon-Macs eine Vorabversion. Die Videos haben an der kurzen Kante etwa 768 Pixel.

- **Niveau:** Einsteiger
- **Hardware:** NVIDIA-GPU ab 8 GB VRAM + 16 GB RAM · Mac mit Apple Silicon (Vorabversion, getestet mit 24 GB)
- **Lizenz:** Apache 2.0 (Code) · MiniMax H3 Community License (Modell, mit Nutzungsbeschränkungen)
- **Links:** [Website](https://comfyui-wiki.com/en/news/2026-10-04-freevideo-h3) · [GitHub](https://github.com/FlashML-org/FreeVideo)

## Installation

### Linux

```bash
# Variante 1: AppImage herunterladen, ausführbar machen und starten
wget https://github.com/FlashML-org/FreeVideo/releases/latest/download/FreeVideo-Linux-x86_64.AppImage
chmod +x FreeVideo-Linux-x86_64.AppImage
./FreeVideo-Linux-x86_64.AppImage

# Variante 2: im Terminal oder auf einem Server installieren
git clone https://github.com/FlashML-org/FreeVideo.git && cd FreeVideo
./setup.sh

# Variante 3: Du hast ComfyUI schon? Dann als Custom Node hinzufügen
cd ComfyUI/custom_nodes
git clone https://github.com/FlashML-org/FreeVideo.git
```

### macOS

```bash
# Nur Apple Silicon, Vorabversion:
# 1. FreeVideo-Mac-arm64.dmg herunterladen:
#    https://github.com/FlashML-org/FreeVideo/releases/latest/download/FreeVideo-Mac-arm64.dmg
# 2. FreeVideo.app in den Ordner "Programme" ziehen
# 3. Öffnen und auf "Install & launch" klicken
# Die App ist noch nicht notarisiert, deshalb blockiert macOS sie beim ersten Start.
# Wie du sie freigibst, steht in docs/Mac.md im Repository.
```

### Windows

```powershell
# Kein Terminal nötig:
# 1. FreeVideo.exe herunterladen:
#    https://github.com/FlashML-org/FreeVideo/releases/latest/download/FreeVideo.exe
# 2. Starten, einen ComfyUI-Ordner auswählen oder neu installieren lassen
# 3. Auf "Install & launch" klicken
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/freevideo/

[Zurück zur Liste](../README.de.md)

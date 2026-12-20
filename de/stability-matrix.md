# Stability Matrix

**Ein Programm installiert und verwaltet ComfyUI, Forge, Fooocus & Co. – samt gemeinsamer Modell-Bibliothek.**

Stability Matrix ist eine Startzentrale für Bild-KI: Per Klick installierst du Oberflächen wie ComfyUI, Stable Diffusion WebUI Forge, Fooocus oder SD.Next und hältst sie aktuell. Alle Oberflächen teilen sich einen Modellordner, und Modelle von CivitAI oder Hugging Face lädst du direkt in der App. Python, Git und andere Abhängigkeiten bringt das portable Programm selbst mit.

- **Niveau:** Einsteiger
- **Hardware:** Nvidia-GPU ab 6–8 GB VRAM empfohlen · Mac nur mit Apple Silicon · viel Speicherplatz für Modelle
- **Lizenz:** AGPL-3.0 (Quellcode); fertige Programmdateien unter eigener EULA
- **Links:** [Website](https://lykos.ai) · [GitHub](https://github.com/LykosAI/StabilityMatrix)

## Installation

### Linux

```bash
# Offizielles Linux-Paket (ZIP mit AppImage) herunterladen
wget https://github.com/LykosAI/StabilityMatrix/releases/latest/download/StabilityMatrix-linux-x64.zip
# Entpacken, ausführbar machen und starten
unzip StabilityMatrix-linux-x64.zip
chmod +x StabilityMatrix.AppImage
./StabilityMatrix.AppImage
# Hinweis: Neuere Versionen brauchen das Paket fuse3 (über deinen Paketmanager installieren).
# Ohne FUSE geht es so:
# ./StabilityMatrix.AppImage --appimage-extract-and-run
```

### macOS

```bash
# Nur für Macs mit Apple Silicon (M1 oder neuer)
# 1. DMG herunterladen:
#    https://github.com/LykosAI/StabilityMatrix/releases/latest/download/StabilityMatrix-macos-arm64.dmg
# 2. Disk-Image öffnen und "Stability Matrix.app" in den Ordner Programme ziehen
# 3. Aus Programme starten – blockiert Gatekeeper, Rechtsklick > "Öffnen" wählen
```

### Windows

```powershell
# 1. ZIP herunterladen:
#    https://github.com/LykosAI/StabilityMatrix/releases/latest/download/StabilityMatrix-win-x64.zip
# 2. In den Ordner entpacken, in dem Stability Matrix liegen soll
# 3. StabilityMatrix.exe starten (bei SmartScreen: "Weitere Informationen" > "Trotzdem ausführen")
# Bei Fehler wegen fehlender c10.dll: Visual C++ Redistributable installieren:
#    https://aka.ms/vc14/vc_redist.x64.exe
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/stability-matrix/

[Zurück zur Liste](../README.de.md)

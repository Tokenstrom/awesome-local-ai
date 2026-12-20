# Yovoice

**Offline-Sprachstudio: Text vorlesen, Stimmen klonen und sogar Songs erzeugen – ohne Cloud und Zeichengebühren**

Yovoice ist eine Desktop-App, die mehrere lokale Sprachmodelle wie IndexTTS, VoxCPM2, OmniVoice und Qwen3-TTS unter einer Oberfläche bündelt. Damit erzeugst du ausdrucksstarke Sprachausgabe, klonst Stimmen aus kurzen Aufnahmen oder beschreibst eine Stimme einfach in Worten. Mit ACE-Step 1.5 entstehen außerdem ganze Songs aus Stil-Beschreibung und Liedtext. Die Oberfläche gibt es auch auf Deutsch. Die Modelle lädst du direkt in der App herunter, eine Kommandozeile brauchst du nicht.

- **Niveau:** Einsteiger
- **Hardware:** CPU reicht (Linux standardmäßig CPU, Vulkan-GPU optional) · Mac mit Apple Silicon via Metal · NVIDIA-GPU unter Windows deutlich schneller · Song-Modell ca. 10 GB
- **Lizenz:** Apache-2.0 (Modelle teils mit eigener Lizenz)
- **Links:** [Website](https://yovoice.leemysw.com) · [GitHub](https://github.com/leemysw/yovoice)

## Installation

### Linux

```bash
# Debian/Ubuntu: Datei yovoice-<version>-linux-x64.deb von github.com/leemysw/yovoice/releases herunterladen, dann im Download-Ordner:
sudo apt install ./yovoice-<version>-linux-x64.deb
# Danach yovoice aus dem Anwendungsmenü starten

# Andere Distributionen: WebKitGTK 4.1 installieren, z. B. Fedora:
sudo dnf install webkit2gtk4.1
# Dann yovoice-<version>-linux-x64.tar.gz entpacken und im entpackten Ordner ausführen:
./install.sh
# Hinweis: Unter Linux gibt es noch kein Auto-Update – neue Versionen wieder von Releases holen
```

### macOS

```bash
# macOS 14+ mit Apple Silicon: Datei yovoice-<version>-macos-arm64.dmg von github.com/leemysw/yovoice/releases herunterladen
# Disk-Image öffnen und yovoice in den Ordner Programme ziehen
# Danach yovoice aus Programme starten
```

### Windows

```powershell
# Windows 10/11 (x64): passende Setup-Datei von github.com/leemysw/yovoice/releases herunterladen
# Ohne NVIDIA-Grafikkarte: die Datei mit Endung -setup.exe
# Mit NVIDIA-Grafikkarte: -cuda12.4-setup.exe (auch für ältere Treiber) oder -cuda13.3-setup.exe (neuer Treiber nötig, kleiner)
# Installer ausführen, danach yovoice über das Startmenü öffnen
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/yovoice/

[Zurück zur Liste](../README.de.md)

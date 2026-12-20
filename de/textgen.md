# TextGen (ehemals text-generation-webui)

**Desktop-App für lokale Sprachmodelle: entpacken, doppelklicken, chatten, ohne Installation und ohne Cloud.**

TextGen von oobabooga ist der Nachfolger der bekannten text-generation-webui und läuft jetzt als eigenständige Desktop-App mit eigenem Fenster. Du lädst ein fertiges Paket für deinen Rechner herunter, in dem alles Nötige schon steckt, und chattest dann offline mit GGUF-Modellen. Die App kann auch Bilder verstehen und Werkzeuge aufrufen, sie sendet keine Telemetrie und bringt auf Wunsch eine OpenAI-kompatible Schnittstelle für andere Programme mit.

- **Niveau:** Einsteiger
- **Hardware:** CPU reicht für kleine Modelle · GPU (NVIDIA/AMD/Vulkan) oder Apple Silicon deutlich schneller
- **Lizenz:** AGPL-3.0
- **Links:** [GitHub](https://github.com/oobabooga/textgen)

## Installation

### Linux

```bash
# 1. Lade auf https://github.com/oobabooga/textgen/releases das passende Paket herunter,
#    z. B. textgen-portable-4.9-linux-cpu.tar.gz (ohne GPU), -vulkan, -rocm7.2 (AMD) oder -cuda12.4 / -cuda13.1 (NVIDIA)
# 2. Paket entpacken
tar -xzf textgen-portable-4.9-linux-cpu.tar.gz
# 3. In den entpackten Ordner wechseln und die App starten (es öffnet sich ein Fenster)
cd <entpackter-ordner>
./textgen
```

### macOS

```bash
# 1. Lade auf https://github.com/oobabooga/textgen/releases das Paket herunter:
#    textgen-portable-4.9-macos-arm64.tar.gz (Apple Silicon) oder -macos-x86_64.tar.gz (Intel)
# 2. Paket entpacken
tar -xzf textgen-portable-4.9-macos-arm64.tar.gz
# 3. Die macOS-Quarantäne vom entpackten Ordner entfernen (laut offizieller Anleitung nötig)
xattr -cr /pfad/zu/deinem/textgen-ordner
# 4. Die App starten
cd /pfad/zu/deinem/textgen-ordner
./textgen
```

### Windows

```powershell
# 1. Lade auf https://github.com/oobabooga/textgen/releases das passende ZIP herunter,
#    z. B. textgen-portable-4.9-windows-cpu.zip, -vulkan, -rocm7.2 (AMD) oder -cuda12.4 / -cuda13.1 (NVIDIA)
#    Tipp: Zeigt nvidia-smi CUDA 13.1 oder neuer an, nimm cuda13.1, sonst cuda12.4
# 2. ZIP entpacken (Rechtsklick > Alle extrahieren)
# 3. Im entpackten Ordner doppelt auf textgen.bat klicken, es öffnet sich ein Fenster
.\textgen.bat
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/textgen/

[Zurück zur Liste](../README.de.md)

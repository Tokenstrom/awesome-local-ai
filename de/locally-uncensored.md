# Locally Uncensored

**Ein Desktop-Programm für alles: Chat, Bilder, Videos und Coding-Agent mit lokaler KI, ohne Terminal**

Locally Uncensored packt Chat mit lokalen Sprachmodellen, Bild- und Videoerzeugung über ComfyUI, einen Coding-Agenten mit Diff-Vorschau und Agenten-Funktionen wie Websuche und MCP in eine App. Beim ersten Start sucht ein Assistent nach laufenden Engines wie Ollama, LM Studio, KoboldCpp oder llama.cpp. Findet er keine, installiert er eine Engine und auf Wunsch ComfyUI mit einem Klick. Die App ist kostenlos und quelloffen. Ein Cloud-Angebot gibt es auch, das ist aber optional und kostet Geld; lokal brauchst du kein Konto.

- **Niveau:** Einsteiger
- **Hardware:** Chat: CPU mit 8 GB RAM reicht für 3B-Modelle · Bilder/Video ab 6–8 GB VRAM · Mac nur Apple Silicon (Beta)
- **Lizenz:** AGPL-3.0
- **Links:** [GitHub](https://github.com/PurpleDoubleD/locally-uncensored)

## Installation

### Linux

```bash
# Unter https://github.com/PurpleDoubleD/locally-uncensored/releases/latest die passende Datei herunterladen:
# Locally.Uncensored_3.1.1_amd64.AppImage (läuft auf jeder Distribution)
# Locally.Uncensored_3.1.1_amd64.deb (Ubuntu/Debian) oder Locally.Uncensored-3.1.1-1.x86_64.rpm (Fedora/openSUSE)
# Dann mit dem gewohnten Paketwerkzeug installieren, z. B. per Doppelklick im Software-Center.
# Beim ersten Start richtet der Assistent Engine und ComfyUI ein.
```

### macOS

```bash
# Nur Apple Silicon und macOS 14 oder neuer (Beta)
# Unter https://github.com/PurpleDoubleD/locally-uncensored/releases/latest die Datei LU_3.1.1_aarch64.dmg herunterladen,
# öffnen und die App in den Programme-Ordner ziehen (signiert und notarisiert).
```

### Windows

```powershell
# Unter https://github.com/PurpleDoubleD/locally-uncensored/releases/latest
# Locally.Uncensored_3.1.1_x64-setup.exe herunterladen und ausführen (empfohlen, alternativ die .msi).
# Warnt SmartScreen mit „Der Computer wurde durch Windows geschützt“: auf „Weitere Informationen“ und dann „Trotzdem ausführen“ klicken.
# Das ist laut Entwickler zu erwarten, weil der Installer noch nicht signiert ist.
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/locally-uncensored/

[Zurück zur Liste](../README.de.md)

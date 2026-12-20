# LocalAI

**Dein eigener KI-Server für Chat, Bilder, Sprache und Video – läuft komplett auf deinem Rechner, auch ohne GPU.**

LocalAI lädt offene Modelle für Chat, Bildgenerierung, Spracherkennung und Sprachausgabe herunter und startet sie lokal. Bedienen kannst du alles über eine Weboberfläche im Browser (http://localhost:8080). Seit Version 5.0 gibt es für macOS und Linux eine Desktop-App, die den Server für dich installiert, aktualisiert, startet und stoppt. Neu sind außerdem Projekte, eine Dateiverwaltung und das Teilen im Team.

- **Niveau:** Etwas Erfahrung
- **Hardware:** CPU reicht · GPU (NVIDIA, AMD, Vulkan) macht es deutlich schneller
- **Lizenz:** MIT
- **Links:** [Website](https://localai.io) · [GitHub](https://github.com/mudler/LocalAI)

## Installation

### Linux

```bash
# Programm installieren (das Skript prüft die Prüfsumme des Downloads)
curl -sSL https://localai.io/install.sh | sh
# Server starten, danach im Browser http://localhost:8080 öffnen
local-ai

# Alternative: Desktop-App von https://github.com/mudler/LocalAI/releases/latest herunterladen
# Alternative mit Docker (nur CPU):
docker run -ti --name local-ai -p 8080:8080 localai/localai:latest
```

### macOS

```bash
# Nur für Apple-Silicon-Macs (M1 und neuer). Am einfachsten: die DMG-Datei der Desktop-App von
# https://github.com/mudler/LocalAI/releases/latest laden und installieren
# Oder im Terminal installieren:
curl -sSL https://localai.io/install.sh | sh
# Server starten, danach im Browser http://localhost:8080 öffnen
local-ai
```

### Windows

```powershell
# Installationsskript herunterladen, ansehen und ausführen (PowerShell)
irm https://localai.io/install.ps1 -OutFile install.ps1
Get-Content .\install.ps1
powershell -ExecutionPolicy Bypass -File .\install.ps1
# Ein kleines Beispielmodell laden
.\local-ai.exe model install huggingface://bartowski/Llama-3.2-1B-Instruct-GGUF:Q4_K_M
# Nur auf dem eigenen Rechner erreichbar starten, danach http://localhost:8080 öffnen
./local-ai.exe --address 127.0.0.1:8080 --api-key your-key-here
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/localai/

[Zurück zur Liste](../README.de.md)

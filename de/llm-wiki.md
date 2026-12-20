# LLM Wiki

**Desktop-App, die aus deinen PDFs, Office-Dateien und Notizen selbstständig ein verlinktes KI-Wiki baut**

LLM Wiki liest deine Dokumente (PDF, DOCX, PPTX, XLSX, EPUB, Bilder, Audio, Webclips) ein und lässt ein Sprachmodell daraus nach und nach ein dauerhaftes, untereinander verlinktes Wiki aufbauen, statt bei jeder Frage alles neu zu durchsuchen. Als Modell kannst du ein lokales über Ollama nutzen, damit nichts dein Haus verlässt; OpenAI, Anthropic, Google oder eigene Endpunkte gehen auch. Besonders ist der eingebaute MCP-Server, über den auch Coding-Agenten auf dein Wissen zugreifen können.

- **Niveau:** Einsteiger
- **Hardware:** CPU reicht für die App · für lokale Modelle über Ollama ab 8 GB RAM, GPU beschleunigt · macOS nur Apple Silicon
- **Lizenz:** GPL-3.0
- **Links:** [GitHub](https://github.com/nashsu/llm_wiki)

## Installation

### Linux

```bash
# Fertiges .deb-Paket der Version 0.6.13 aus den offiziellen Releases laden (Debian/Ubuntu, x86_64)
wget https://github.com/nashsu/llm_wiki/releases/download/v0.6.13/LLM.Wiki_0.6.13_amd64.deb
# Installieren
sudo apt install ./LLM.Wiki_0.6.13_amd64.deb
# Alternativ ohne Installation: AppImage laden und starten
wget https://github.com/nashsu/llm_wiki/releases/download/v0.6.13/LLM.Wiki_0.6.13_amd64.AppImage
chmod +x LLM.Wiki_0.6.13_amd64.AppImage
./LLM.Wiki_0.6.13_amd64.AppImage
# Danach in den Einstellungen einen Anbieter wählen, z. B. Ollama für lokale Modelle
```

### macOS

```bash
# .dmg für Apple Silicon aus den offiziellen Releases laden
curl -LO https://github.com/nashsu/llm_wiki/releases/download/v0.6.13/LLM.Wiki_0.6.13_aarch64.dmg
# Öffnen und die App in den Programme-Ordner ziehen
open LLM.Wiki_0.6.13_aarch64.dmg
# Danach in den Einstellungen einen Anbieter wählen, z. B. Ollama für lokale Modelle
```

### Windows

```powershell
# Installer aus den offiziellen Releases laden
Invoke-WebRequest -Uri https://github.com/nashsu/llm_wiki/releases/download/v0.6.13/LLM.Wiki_0.6.13_x64-setup.exe -OutFile LLM.Wiki_0.6.13_x64-setup.exe
# Installer starten und durchklicken
.\LLM.Wiki_0.6.13_x64-setup.exe
# Danach in den Einstellungen einen Anbieter wählen, z. B. Ollama für lokale Modelle
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/llm-wiki/

[Zurück zur Liste](../README.de.md)

# MoneyPrinterTurbo

**Gib ein Thema ein und bekomme ein fertiges Kurzvideo mit Skript, Stimme, Untertiteln und Musik.**

Du tippst ein Thema oder Stichwort ein, und MoneyPrinterTurbo erledigt den Rest im Browser: Es lässt eine KI das Skript schreiben, sucht passendes Stock-Material bei Pexels oder Pixabay, spricht den Text mit Edge TTS ein (dafür brauchst du keinen API-Schlüssel) und setzt alles mit Untertiteln und Hintergrundmusik zu Hoch- oder Querformat-Clips zusammen. Für das Skript brauchst du ein Sprachmodell: entweder einen API-Schlüssel eines Cloud-Anbieters oder komplett lokal über Ollama. Für das Stock-Material holst du dir einen kostenlosen Pexels- oder Pixabay-Schlüssel und trägst ihn in den Grundeinstellungen der Oberfläche ein.

- **Niveau:** Etwas Erfahrung
- **Hardware:** CPU reicht (mind. 4 Kerne, 4 GB RAM) · GPU nicht nötig
- **Lizenz:** MIT
- **Links:** [GitHub](https://github.com/harry0703/MoneyPrinterTurbo)

## Installation

### Linux

```bash
# uv installieren (offizieller Installer von Astral)
curl -LsSf https://astral.sh/uv/install.sh | sh
# Projekt herunterladen
git clone https://github.com/harry0703/MoneyPrinterTurbo.git
cd MoneyPrinterTurbo
# Python 3.11 und Abhängigkeiten installieren
uv python install 3.11
uv sync --frozen
# Weboberfläche starten, danach http://127.0.0.1:8501 öffnen
sh webui.sh
```

### macOS

```bash
# uv installieren (offizieller Installer von Astral)
curl -LsSf https://astral.sh/uv/install.sh | sh
# Projekt herunterladen
git clone https://github.com/harry0703/MoneyPrinterTurbo.git
cd MoneyPrinterTurbo
# Python 3.11 und Abhängigkeiten installieren
uv python install 3.11
uv sync --frozen
# Weboberfläche starten, danach http://127.0.0.1:8501 öffnen
sh webui.sh
```

### Windows

```powershell
# Am einfachsten: Lade das .7z-Paket unter "Assets" beim neuesten Release herunter (nicht den Quellcode-ZIP)
# https://github.com/harry0703/MoneyPrinterTurbo/releases
# Entpacke es in einen Pfad ohne Leerzeichen, Sonderzeichen oder chinesische Zeichen
# Führe einmal update.bat aus und starte danach start.bat

# Alternativ manuell mit uv (PowerShell):
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
git clone https://github.com/harry0703/MoneyPrinterTurbo.git
cd MoneyPrinterTurbo
uv python install 3.11
uv sync --frozen
# Weboberfläche starten, danach http://127.0.0.1:8501 öffnen
.\webui.bat
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/moneyprinterturbo/

[Zurück zur Liste](../README.de.md)

# OpenWork

**Desktop-App, in der KI-Agenten mit deinen lokalen Dateien arbeiten – freie Alternative zu Claude Cowork.**

OpenWork ist eine Desktop-App für macOS, Windows und Linux. Darin erledigen KI-Agenten Aufgaben direkt mit deinen Dateien, zum Beispiel Dokumente sortieren, zusammenfassen oder überarbeiten. Sie baut auf OpenCode auf und arbeitet mit über 50 Modellanbietern, mit eigenen API-Schlüsseln oder komplett lokal über Ollama. Damit bekommst du ohne Abo einen Assistenten im Stil von Claude Cowork, der Aufgaben selbst erledigt.

- **Niveau:** Einsteiger
- **Hardware:** CPU reicht mit Cloud-Modell (eigener API-Schlüssel) · lokal über Ollama: ab 16 GB RAM oder GPU ab 8 GB VRAM empfehlenswert
- **Lizenz:** MIT (außer Team-Modul ee/, das nur als Quelltext einsehbar ist)
- **Links:** [Website](https://openworklabs.com) · [GitHub](https://github.com/different-ai/openwork)

## Installation

### Linux

```bash
# AppImage (x86_64) herunterladen – Version laut offizieller Download-Seite
wget https://github.com/different-ai/openwork/releases/download/v0.18.75/openwork-linux-x86_64-0.18.75.AppImage
# ausführbar machen und starten
chmod +x openwork-linux-x86_64-0.18.75.AppImage
./openwork-linux-x86_64-0.18.75.AppImage
# Für lokale Modelle vorher Ollama installieren und ein Modell laden
```

### macOS

```bash
# Passende .dmg herunterladen (Apple Silicon M1+ bzw. Intel):
# https://github.com/different-ai/openwork/releases/download/v0.18.75/openwork-mac-arm64-0.18.75.dmg
# https://github.com/different-ai/openwork/releases/download/v0.18.75/openwork-mac-x64-0.18.75.dmg
# .dmg öffnen und OpenWork in den Programme-Ordner ziehen
```

### Windows

```powershell
# Installer herunterladen und ausführen (x64)
Invoke-WebRequest -Uri https://github.com/different-ai/openwork/releases/download/v0.18.75/openwork-win-x64-0.18.75.exe -OutFile openwork-setup.exe
.\openwork-setup.exe
# Für ARM-Geräte: openwork-win-arm64-0.18.75.exe aus demselben Release nehmen
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/openwork/

[Zurück zur Liste](../README.de.md)

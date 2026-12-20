# oMLX

**Lokaler KI-Server für Apple-Silicon-Macs mit Menüleisten-App, eingebautem Chat und Modell-Download**

oMLX lässt Sprachmodelle schnell auf deinem Mac mit M-Chip laufen. Du steuerst es bequem über die Menüleiste. Unter localhost:8000/admin findest du ein Dashboard mit Chatfenster und Modellverwaltung und kannst Modelle direkt von Hugging Face herunterladen. Weil der Zwischenspeicher (KV-Cache) auf RAM und SSD verteilt wird, bleiben auch lange Unterhaltungen flott. Zusätzlich gibt es eine OpenAI- und Anthropic-kompatible Schnittstelle für andere Apps.

- **Niveau:** Einsteiger
- **Hardware:** Nur Mac mit Apple Silicon (M1–M5) und macOS 15 Sequoia oder neuer · 16 GB RAM oder mehr empfohlen
- **Lizenz:** Apache-2.0
- **Links:** [GitHub](https://github.com/jundot/omlx)

## Installation

### macOS

```bash
# Einfachster Weg: die .dmg von https://github.com/jundot/omlx/releases laden und die App in den Programme-Ordner ziehen

# Alternativ per Homebrew (ohne vollständiges Xcode):
brew tap jundot/omlx https://github.com/jundot/omlx
brew install jundot/omlx/omlx

# Server im Hintergrund starten
omlx start

# Danach im Browser den Chat öffnen: http://localhost:8000/admin/chat

# Später aktualisieren
brew update && brew upgrade omlx
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/omlx/

[Zurück zur Liste](../README.de.md)

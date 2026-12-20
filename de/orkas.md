# Orkas

**Desktop-App mit einem ganzen KI-Team: Ein Chef-Agent verteilt Aufgaben an 16 Spezial-Agenten**

In Orkas steuert ein Commander-Agent 16 eingebaute Fach-Agenten, zum Beispiel für Recherche, Texte oder Automatisierungen. Auf Wunsch bindet er auch Coding-Agenten wie Claude Code oder Codex ein. Die fertige App bringt 500 Start-Credits für das eigene Orkas-Modell mit. Du kannst aber auch eigene API-Schlüssel nutzen oder lokale Modelle aus Ollama oder LM Studio anbinden: Einstellungen → Models → Chat → Add model → Custom, dann eine OpenAI-kompatible Adresse eintragen. Die aus dem Quellcode gebaute Version läuft mit einem lokalen Modell auch komplett offline.

- **Niveau:** Etwas Erfahrung
- **Hardware:** CPU reicht (Cloud-Modell oder externes lokales Modell) · für lokale Modelle je nach Größe 16 GB RAM oder eine GPU
- **Lizenz:** MIT
- **Links:** [Website](https://orkas.ai) · [GitHub](https://github.com/Orkas-AI/Orkas)

## Installation

### Linux

```bash
# Für Linux gibt es noch keinen Installer, also Start aus dem Quellcode
# Voraussetzungen: Node.js 22.12+ (empfohlen 24 LTS), glibc 2.34+, x64 oder arm64
git clone https://github.com/Orkas-AI/Orkas.git
cd Orkas
./run.sh
# Bei Fehlern mit nativen Abhängigkeiten:
npm run native:repair
```

### macOS

```bash
# Empfohlen: fertige App (macOS 12+, Apple Silicon und Intel) von
# https://orkas.ai/download/ herunterladen und installieren
# Alternativ aus dem Quellcode (braucht Node.js 22.12+):
git clone https://github.com/Orkas-AI/Orkas.git
cd Orkas
./run.sh
```

### Windows

```powershell
# Empfohlen: fertigen Installer (Windows 10+) von https://orkas.ai/download/ laden
# Alternativ aus dem Quellcode (braucht Git und Node.js 22.12+):
git clone https://github.com/Orkas-AI/Orkas.git
cd Orkas
.\run.cmd
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/orkas/

[Zurück zur Liste](../README.de.md)

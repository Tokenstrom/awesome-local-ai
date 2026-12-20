# AnythingLLM Desktop

**Desktop-App zum Chatten mit deinen eigenen PDFs und Dokumenten – lokal, privat und ohne Einrichtungsaufwand.**

AnythingLLM ist eine Komplett-App für lokale KI. Du ziehst PDFs, Word-Dateien oder Webseiten hinein und stellst Fragen dazu, die eingebaute Dokumentensuche (RAG) liefert dir die Antworten samt Quellen. Ein Sprachmodell läuft direkt in der App mit, du kannst aber auch Ollama oder LM Studio anbinden. Agenten, Werkzeuge über MCP und ein Meeting-Assistent sind ebenfalls dabei, Programmierkenntnisse brauchst du nicht.

- **Niveau:** Einsteiger
- **Hardware:** CPU reicht für kleine Modelle · ab 16 GB RAM oder GPU bzw. Apple Silicon deutlich schneller
- **Lizenz:** MIT
- **Links:** [Website](https://anythingllm.com) · [GitHub](https://github.com/Mintplex-Labs/anything-llm)

## Installation

### Linux

```bash
# Installer-Skript herunterladen
curl -fsSL https://cdn.anythingllm.com/latest/installer.sh -o installer.sh
# Skript ausführbar machen
chmod +x installer.sh
# Installer starten (nicht als root; die Frage nach der AppArmor-Regel unter Ubuntu mit Ja beantworten)
./installer.sh
# App starten (liegt standardmäßig in deinem Home-Ordner)
./AnythingLLMDesktop.AppImage
```

### macOS

```bash
# Installation per Homebrew
brew install --cask anythingllm
# Alternativ die .dmg herunterladen und in den Programme-Ordner ziehen:
# Apple Silicon: https://cdn.anythingllm.com/latest/AnythingLLMDesktop-Silicon.dmg
# Intel:         https://cdn.anythingllm.com/latest/AnythingLLMDesktop.dmg
```

### Windows

```powershell
# Installer herunterladen (x64): https://cdn.anythingllm.com/latest/AnythingLLMDesktop.exe
# ARM64-Variante: https://cdn.anythingllm.com/latest/AnythingLLMDesktop-Arm64.exe
# Per Doppelklick installieren ("Nur für aktuellen Benutzer" wählen) oder still im Download-Ordner:
.\AnythingLLMDesktop.exe /S
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/anythingllm/

[Zurück zur Liste](../README.de.md)

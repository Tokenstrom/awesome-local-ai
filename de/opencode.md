# OpenCode

**Der beliebteste offene Coding-Agent: plant, schreibt und testet Code direkt in deinem Projekt.**

OpenCode arbeitet im Terminal wie ein Kollege: Es liest dein Projekt, führt Befehle aus, ändert Dateien und erklärt, was es tut. Mit einem lokalen Modell über Ollama kostet das nichts und dein Code bleibt auf deinem Rechner – Cloud-Modelle lassen sich aber auch einbinden.
Voraussetzung für den lokalen Betrieb: Ollama ist installiert. Klappen Werkzeug-Aufrufe nicht, in Ollama die Kontextlänge auf 32k erhöhen (Ollama-App → Einstellungen → Context length).

- **Niveau:** Etwas Erfahrung
- **Hardware:** qwen3-coder:30b braucht ca. 20 GB (V)RAM · Cloud-Modelle gehen auf jedem Rechner
- **Lizenz:** MIT
- **Links:** [Website](https://opencode.ai) · [GitHub](https://github.com/anomalyco/opencode)

## Installation

### Linux

```bash
curl -fsSL https://opencode.ai/install | bash
export PATH="$HOME/.opencode/bin:$PATH"    # gilt ab dem nächsten Terminal automatisch
ollama pull qwen3-coder:30b
# Ollama als Anbieter eintragen (überschreibt eine vorhandene globale OpenCode-Konfiguration):
mkdir -p ~/.config/opencode && cat > ~/.config/opencode/opencode.json <<'EOF'
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama (lokal)",
      "options": { "baseURL": "http://localhost:11434/v1" },
      "models": { "qwen3-coder:30b": { "name": "Qwen3 Coder 30B" } }
    }
  }
}
EOF
cd dein-projekt && opencode
# In OpenCode "/models" eingeben und "Qwen3 Coder 30B" wählen, dann einfach losschreiben
```

### macOS

```bash
curl -fsSL https://opencode.ai/install | bash
export PATH="$HOME/.opencode/bin:$PATH"    # gilt ab dem nächsten Terminal automatisch
ollama pull qwen3-coder:30b
# Ollama als Anbieter eintragen (überschreibt eine vorhandene globale OpenCode-Konfiguration):
mkdir -p ~/.config/opencode && cat > ~/.config/opencode/opencode.json <<'EOF'
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama (lokal)",
      "options": { "baseURL": "http://localhost:11434/v1" },
      "models": { "qwen3-coder:30b": { "name": "Qwen3 Coder 30B" } }
    }
  }
}
EOF
cd dein-projekt && opencode
# In OpenCode "/models" eingeben und "Qwen3 Coder 30B" wählen, dann einfach losschreiben
```

### Windows

```powershell
# Am zuverlässigsten in WSL (Ubuntu) mit der Linux-Anleitung. Direkt unter Windows (braucht Node.js):
npm install -g opencode-ai
ollama pull qwen3-coder:30b
# Konfiguration wie bei Linux als %USERPROFILE%\.config\opencode\opencode.json anlegen, dann:
cd dein-projekt; opencode
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/opencode/

[Zurück zur Liste](../README.de.md)

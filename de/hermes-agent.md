# Hermes Agent

**Persönlicher KI-Agent von Nous Research, der sich an dich erinnert und aus erledigten Aufgaben dazulernt.**

Hermes Agent ist ein KI-Assistent fürs Terminal. Er merkt sich Dinge über deine Sitzungen hinweg, legt sich aus erledigten Aufgaben eigene „Skills“ an, plant wiederkehrende Aufgaben und ist auf Wunsch auch über Telegram, Discord, Signal oder WhatsApp erreichbar. Er läuft mit Cloud-Anbietern, aber auch komplett lokal mit Ollama: Am einfachsten startest du ihn mit „ollama launch hermes“. Wähl dafür ein Modell, das Tool-Calling beherrscht, und einen großen Kontext.

- **Niveau:** Etwas Erfahrung
- **Hardware:** CPU reicht für den Agenten · für lokale Modelle mit Ollama GPU ab 8–12 GB VRAM oder Mac mit 16 GB+ empfohlen
- **Lizenz:** MIT
- **Links:** [Website](https://hermes-agent.nousresearch.com) · [GitHub](https://github.com/NousResearch/hermes-agent)

## Installation

### Linux

```bash
# Variante A: über Ollama (installiert Hermes und wählt ein lokales Modell aus)
ollama launch hermes

# Variante B: Hermes direkt installieren
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
# Shell neu laden und starten
source ~/.bashrc
hermes
# Lokal mit Ollama: im Assistenten More providers… → Custom endpoint → http://127.0.0.1:11434/v1, API-Key leer lassen

# Modell später wechseln
hermes model
```

### macOS

```bash
# Variante A: über Ollama (installiert Hermes und wählt ein lokales Modell aus)
ollama launch hermes

# Variante B: Hermes direkt installieren
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
# Shell neu laden und starten
source ~/.zshrc
hermes

# Modell später wechseln
hermes model
```

### Windows

```powershell
# In PowerShell: Hermes installieren (holt Python, Node.js, FFmpeg usw. automatisch)
iex (irm https://hermes-agent.nousresearch.com/install.ps1)
# PowerShell neu öffnen und starten
hermes
# Alternative mit installiertem Ollama:
ollama launch hermes
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/hermes-agent/

[Zurück zur Liste](../README.de.md)

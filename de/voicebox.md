# Voicebox

**Lokales KI-Sprachstudio: Stimmen klonen, Texte vorlesen lassen und diktieren, ohne Cloud**

Voicebox ist eine Desktop-App, in der du Stimmen aus kurzen Proben klonst und Sprache in 23 Sprachen erzeugst. Dafür stehen acht TTS-Engines zur Auswahl, darunter Qwen3-TTS, Chatterbox Multilingual und Kokoro. Dazu kommt Diktieren per Tastenkürzel mit Whisper. Das Besondere: Alle Modelle verwaltest du in einer Oberfläche, und es läuft auf vielen Grafikkarten (NVIDIA, AMD, Intel Arc, Apple Silicon) oder notfalls nur auf der CPU.

- **Niveau:** Etwas Erfahrung
- **Hardware:** CPU reicht (z. B. mit Kokoro) · GPU oder Apple Silicon deutlich schneller
- **Lizenz:** MIT
- **Links:** [Website](https://voicebox.sh) · [GitHub](https://github.com/jamiepine/voicebox)

## Installation

### Linux

```bash
# Für Linux gibt es noch kein fertiges Paket, du musst die App selbst bauen.
# Voraussetzungen: Git, Rust, Bun, just (cargo install just) und die Tauri-Systempakete
git clone https://github.com/jamiepine/voicebox.git
cd voicebox
# Abhängigkeiten einrichten
just setup
# App bauen, das Ergebnis liegt danach in tauri/src-tauri/target/release/bundle/
just build
```

### macOS

```bash
# DMG herunterladen und wie gewohnt installieren:
# Apple Silicon (M1–M4): https://voicebox.sh/download/mac-arm
# Intel-Mac: https://voicebox.sh/download/mac-intel
```

### Windows

```powershell
# MSI-Installer herunterladen und per Doppelklick ausführen:
# https://voicebox.sh/download/windows
# Alle Versionen: https://github.com/jamiepine/voicebox/releases/latest
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/voicebox/

[Zurück zur Liste](../README.de.md)

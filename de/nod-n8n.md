# Nod

**KI-Agent mit eigenem Computer: Er erledigt Aufgaben auf echten Websites für dich und fragt vorher nach.**

Nod ist eine Desktop-App vom n8n-Team. Darin arbeitet ein persönlicher Agent in einer abgeschotteten Umgebung mit eigenem Browser. Er hakt bei offenen Rechnungen nach, bereitet Termine vor oder kündigt Probeabos und fragt dich, bevor er etwas Wichtiges tut. Das Sprachmodell wählst du selbst: einen API-Schlüssel (OpenAI, Anthropic, Gemini, OpenRouter …), dein ChatGPT-Plus-Abo oder ein lokales Modell über Ollama oder LM Studio. Achtung: Nod schickt standardmäßig Nutzungsdaten an n8n. Das schaltest du unter Einstellungen → Privacy & data → Share usage data ab.

- **Niveau:** Etwas Erfahrung
- **Hardware:** Normaler PC reicht mit Cloud-Modell · lokaler Agent: ca. 2 GB Download, Virtualisierung (KVM/WSL 2) · lokales LLM braucht starke GPU
- **Lizenz:** Apache-2.0
- **Links:** [Website](https://nod.n8n.io) · [GitHub](https://github.com/n8n-io/nod)

## Installation

### Linux

```bash
# Vorschau als Flatpak (64-Bit Intel/AMD, GNOME Keyring oder KWallet nötig)
# 1. Flathub hinzufügen (Flatpak vorher über die Paketverwaltung installieren)
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
# 2. Unter https://github.com/n8n-io/nod/releases alle Dateien nod-linux-x64.flatpak.partNN
#    und SHA256SUMS-linux-x64 in einen leeren Ordner laden, dann dort ausführen:
cat nod-linux-x64.flatpak.part[0-9][0-9] > nod-linux-x64.flatpak && sha256sum --check SHA256SUMS-linux-x64 && flatpak install --user ./nod-linux-x64.flatpak
# 3. Starten (oder über das Anwendungsmenü)
flatpak run io.n8n.Nod
```

### macOS

```bash
# macOS 14 oder neuer
# Apple Silicon (M-Chip): https://github.com/n8n-io/nod/releases/latest/download/nod-arm64.dmg
# Intel-Mac: https://github.com/n8n-io/nod/releases/latest/download/nod-x64.dmg
# DMG öffnen, Nod in den Ordner Programme ziehen und starten
# Beim Start "Get started" wählen (lokal) oder "Connect to a server"
```

### Windows

```powershell
# Windows 11 x64 (Vorschau). Lokaler Agent braucht WSL 2 und mind. 20 GB freien Speicher
# Installer laden und ausführen:
# https://github.com/n8n-io/nod/releases/latest/download/nod-Setup-x64.exe
# SmartScreen kann bei neuen Versionen warnen
# Danach "Get started" wählen und den Hinweisen zur WSL-Einrichtung folgen
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/nod-n8n/

[Zurück zur Liste](../README.de.md)

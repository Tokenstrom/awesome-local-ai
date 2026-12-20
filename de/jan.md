# Jan

**Dein eigenes ChatGPT als App – Modelle per Klick laden, alles bleibt offline.**

Jan ist eine Desktop-App für lokale Sprachmodelle: Im eingebauten Hub ein Modell auswählen, herunterladen, losschreiben – ohne Terminal und ohne Konto. Deine Chats verlassen den Rechner nicht.
Auf Wunsch spricht Jan auch mit Cloud-Anbietern und stellt einen lokalen, OpenAI-kompatiblen Server bereit (localhost:1337), den andere Programme nutzen können.

- **Niveau:** Einsteiger
- **Hardware:** 8 GB RAM für kleine Modelle (3B), 16 GB für 7–8B · NVIDIA-, AMD- und Apple-Grafik werden genutzt
- **Lizenz:** Apache-2.0
- **Links:** [Website](https://jan.ai) · [GitHub](https://github.com/janhq/jan)

## Installation

### Linux

```bash
# Flatpak einrichten (Ubuntu/Debian; bei Fedora und Linux Mint ist es schon da):
sudo apt install -y flatpak
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install -y --user flathub ai.jan.Jan
flatpak run ai.jan.Jan
# In Jan links auf "Hub", ein Modell wählen (z. B. Gemma oder Qwen, passend zu deinem Speicher), "Download", dann "Use"
```

### macOS

```bash
# App laden: https://jan.ai (Download → macOS), in "Programme" ziehen und starten
# In Jan links auf "Hub", ein Modell wählen, "Download", dann "Use"
```

### Windows

```powershell
winget install Jan.Jan
# Jan aus dem Startmenü öffnen, links auf "Hub", ein Modell wählen, "Download", dann "Use"
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/jan/

[Zurück zur Liste](../README.de.md)

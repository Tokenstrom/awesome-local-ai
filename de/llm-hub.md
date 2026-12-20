# LLM Hub

**Eine App für lokalen KI-Chat, Bilder, Video und Musik – auf Handy und PC, komplett offline**

LLM Hub bündelt viele KI-Werkzeuge in einer App: Chat mit lokalen Sprachmodellen, Bild-, Video- und Musikerzeugung, auf dem Handy außerdem Vorlesen, Transkribieren und Stimmklon. Die neue Desktop-Version stellt die lokalen Modelle über eine OpenAI- und Anthropic-kompatible Schnittstelle auch anderen Programmen bereit. Ein Konto oder eine Cloud brauchst du nicht. Modelle lädst du direkt in der App unter Einstellungen → Download Models herunter.

- **Niveau:** Einsteiger
- **Hardware:** Aktuelles Smartphone oder PC mit 16 GB RAM · Mac nur mit Apple Silicon und macOS 26
- **Lizenz:** PolyForm Noncommercial 1.0.0 (Quellcode offen, privat kostenlos, kommerziell nur mit Erlaubnis)
- **Links:** [Website](https://github.com/timmyy123/LLM-Hub) · [GitHub](https://github.com/timmyy123/LLM-Hub)

## Installation

### Linux

```bash
# Ubuntu 24.04+/Debian: .deb-Paket herunterladen und installieren
wget https://github.com/timmyy123/LLM-Hub/releases/download/desktop-v0.1.3/llmhub_0.1.3_amd64.deb
sudo apt install ./llmhub_0.1.3_amd64.deb

# Andere Distributionen (GTK 4 und libadwaita 1.4+ nötig): AppImage
wget https://github.com/timmyy123/LLM-Hub/releases/download/desktop-v0.1.3/LLMHub-0.1.3-x86_64.AppImage
chmod +x LLMHub-0.1.3-x86_64.AppImage
./LLMHub-0.1.3-x86_64.AppImage
# In der App: Settings → Download Models → Modell laden, dann loschatten
```

### macOS

```bash
# Nur Apple Silicon mit macOS 26 oder neuer
# DMG herunterladen, öffnen und "LLM Hub Desktop" in den Programme-Ordner ziehen:
# https://github.com/timmyy123/LLM-Hub/releases/download/desktop-v0.1.3/LLMHub-0.1.3-macos-arm64.dmg
# iPhone/iPad: App "LLM Hub" im App Store installieren
```

### Windows

```powershell
# Installer herunterladen und ausführen (Intel/AMD-PC, Windows 10 2004 oder neuer):
# https://github.com/timmyy123/LLM-Hub/releases/download/desktop-v0.1.3/LLMHub-0.1.3-win-x64-setup.exe
# Snapdragon-PCs: LLMHub-0.1.3-win-arm64-setup.exe
# Der Installer ist noch nicht signiert: bei der Warnung "Weitere Informationen" → "Trotzdem ausführen" klicken
# Android: App "LLM Hub" bei Google Play installieren
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/llm-hub/

[Zurück zur Liste](../README.de.md)

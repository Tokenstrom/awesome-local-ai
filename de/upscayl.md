# Upscayl

**Fotos per KI hochskalieren und schärfen – als normale App.**

Upscayl vergrößert unscharfe oder kleine Bilder auf das Vier- bis Sechzehnfache. Einfach Bild reinziehen, Modell wählen, fertig.

- **Niveau:** Einsteiger
- **Hardware:** GPU mit Vulkan-Unterstützung (fast jede Grafikkarte)
- **Lizenz:** AGPL-3.0
- **Links:** [Website](https://upscayl.org) · [GitHub](https://github.com/upscayl/upscayl)

## Installation

### Linux

```bash
# Flatpak einrichten (Ubuntu/Debian; bei Fedora und Linux Mint ist es schon da):
sudo apt install -y flatpak
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install -y --user flathub org.upscayl.Upscayl
flatpak run org.upscayl.Upscayl
# Nach dem ersten Mal auch im App-Menü zu finden
```

### macOS

```bash
# App laden: https://upscayl.org (Download → macOS), in "Programme" ziehen und starten
```

### Windows

```powershell
winget install Upscayl.Upscayl
# oder Installer von https://upscayl.org
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/upscayl/

[Zurück zur Liste](../README.de.md)

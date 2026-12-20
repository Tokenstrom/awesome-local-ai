# Buzz

**Audio und Videos per Klick abtippen lassen – als normale App.**

Buzz nutzt Whisper, um Interviews, Sprachnachrichten oder Videos zu transkribieren und Untertitel zu erzeugen. Alles bleibt auf deinem Rechner.

- **Niveau:** Einsteiger
- **Hardware:** CPU reicht, GPU ist schneller
- **Lizenz:** MIT
- **Links:** [GitHub](https://github.com/chidiwilliams/buzz)

## Installation

### Linux

```bash
# Flatpak einrichten (Ubuntu/Debian; bei Fedora und Linux Mint ist es schon da):
sudo apt install -y flatpak
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install -y --user flathub io.github.chidiwilliams.Buzz
flatpak run io.github.chidiwilliams.Buzz
```

### macOS

```bash
# .dmg laden (Apple Silicon): https://sourceforge.net/projects/buzz-captions/files/
```

### Windows

```powershell
# Installer laden: https://sourceforge.net/projects/buzz-captions/files/
# Warnung beim Start: "Weitere Informationen" → "Trotzdem ausführen"
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/buzz/

[Zurück zur Liste](../README.de.md)

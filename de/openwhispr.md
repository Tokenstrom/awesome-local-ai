# OpenWhispr

**Diktier-App für alle Systeme: Tastenkürzel drücken, sprechen – der Text landet direkt im aktiven Programm.**

OpenWhispr wandelt deine Sprache per Tastenkürzel in Text um und fügt ihn automatisch dort ein, wo dein Cursor steht, etwa in Mail, Chat oder Textverarbeitung. Mit lokalen Modellen wie Whisper oder NVIDIA Parakeet bleibt alles auf deinem Rechner, ganz ohne Konto oder API-Schlüssel. Cloud-Anbieter mit eigenem Schlüssel sind nur eine zusätzliche Option. Dazu kommen Meeting-Aufnahmen mit Sprechererkennung und ein optionaler KI-Agent.

- **Niveau:** Einsteiger
- **Hardware:** CPU reicht · GPU oder Apple Silicon macht die lokale Erkennung schneller
- **Lizenz:** MIT
- **Links:** [Website](https://docs.openwhispr.com) · [GitHub](https://github.com/OpenWhispr/openwhispr)

## Installation

### Linux

```bash
# Lade die passende Datei von https://github.com/OpenWhispr/openwhispr/releases/latest herunter

# Debian, Ubuntu, Mint, Pop!_OS (.deb)
sudo apt install ./OpenWhispr-*-linux-x64.deb

# Fedora, RHEL, openSUSE (.rpm)
sudo dnf install ./OpenWhispr-*-linux-x64.rpm

# Oder als AppImage (jede Distribution, ohne Installation)
chmod +x OpenWhispr-*.AppImage
./OpenWhispr-*.AppImage

# Optional unter Wayland: Zugriff für den Einfüge-Helfer (danach ab- und wieder anmelden)
sudo usermod -aG input $USER
```

### macOS

```bash
# Variante 1: Lade die .dmg für Apple Silicon oder Intel von https://github.com/OpenWhispr/openwhispr/releases/latest herunter,
# zieh OpenWhispr in den Ordner Programme und starte die App von dort

# Variante 2: über Homebrew (Cask wird von der Community gepflegt)
brew install --cask openwhispr

# Beim ersten Start fragt die App nach Mikrofon- und Bedienungshilfen-Zugriff (für das automatische Einfügen)
```

### Windows

```powershell
# Lade den .exe-Installer von https://github.com/OpenWhispr/openwhispr/releases/latest herunter
# Führ den Installer aus, er legt Verknüpfungen auf dem Desktop und im Startmenü an
# Hinweis: Die SmartScreen-Warnung kann bei neuen Versionen trotz Signatur auftauchen
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/openwhispr/

[Zurück zur Liste](../README.de.md)

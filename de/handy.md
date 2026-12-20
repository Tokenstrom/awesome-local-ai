# Handy

**Diktieren statt tippen – Taste drücken, sprechen, der Text landet in jedem Programm.**

Handy ist eine kleine Diktier-App: Du hältst eine Tastenkombination gedrückt, sprichst, lässt los – und der erkannte Text wird direkt dort eingefügt, wo dein Cursor steht, ob im Browser, in Word oder im Chat. Die Spracherkennung (Whisper oder Parakeet) läuft komplett offline auf deinem Rechner.
Die Tastenkombination legst du beim ersten Start in den Einstellungen fest, dort lädst du auch das Erkennungsmodell (für Deutsch z. B. Whisper Turbo oder Parakeet V3).

- **Niveau:** Einsteiger
- **Hardware:** CPU reicht (Parakeet V3), mit Grafikkarte schneller · Modelle 0,5–1,6 GB
- **Lizenz:** MIT
- **Links:** [Website](https://handy.computer) · [GitHub](https://github.com/cjpais/Handy)

## Installation

### Linux

```bash
# Ubuntu/Debian: Hilfsprogramme zum Einfügen des Texts (X11: xdotool, Wayland: wtype) und neueste Version installieren
sudo apt install -y libgtk-layer-shell0 xdotool wtype
wget -O handy.deb "$(curl -s https://api.github.com/repos/cjpais/Handy/releases/latest | grep -o 'https://[^"]*_amd64\.deb' | head -1)"
sudo apt install ./handy.deb
# Danach "Handy" im App-Menü starten. Unter Wayland die Tastenkombination in den Systemeinstellungen auf
# den Befehl "handy --toggle-transcription" legen.
```

### macOS

```bash
brew install --cask handy
# oder App von https://handy.computer laden; beim ersten Start Mikrofon- und Bedienungshilfen-Zugriff erlauben
```

### Windows

```powershell
winget install cjpais.Handy
# Handy aus dem Startmenü öffnen, Modell laden, Tastenkombination festlegen
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/handy/

[Zurück zur Liste](../README.de.md)

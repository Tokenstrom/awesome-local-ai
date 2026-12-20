# Meetily

**Meeting-Assistent, der Besprechungen aufnimmt, lokal abtippt und dir eine Zusammenfassung schreibt**

Meetily nimmt Mikrofon und Systemton deiner Online-Meetings auf und tippt sie mit Whisper oder Parakeet direkt auf deinem Rechner ab. Danach schreibt ein lokales Modell (eingebaut oder über Ollama) eine Zusammenfassung. Wenn du willst, kannst du dafür auch einen Cloud-Anbieter nehmen, dann geht aber nur der Text raus. Du kannst auch fertige Audiodateien importieren. Die Desktop-App installierst du ganz normal, Programmierkenntnisse brauchst du nicht.

- **Niveau:** Einsteiger
- **Hardware:** CPU reicht (Windows: x64 mit AVX2) · Apple Silicon oder GPU macht es schneller
- **Lizenz:** MIT
- **Links:** [Website](https://meetily.ai) · [GitHub](https://github.com/Zackriya-Solutions/meetily)

## Installation

### Linux

```bash
# Ein-Zeilen-Installer (installiert das .deb-Paket, braucht x86_64 und glibc 2.35 oder neuer)
curl -fsSL https://raw.githubusercontent.com/Zackriya-Solutions/meetily/main/scripts/install-linux.sh | sh

# Alternative: AppImage statt .deb installieren
curl -fsSL https://raw.githubusercontent.com/Zackriya-Solutions/meetily/main/scripts/install-linux.sh | sh -s -- --appimage

# Oder von Hand: .deb herunterladen und installieren
wget https://github.com/Zackriya-Solutions/meetily/releases/download/v0.5.0/meetily_0.5.0_amd64.deb
sudo apt install ./meetily_0.5.0_amd64.deb
```

### macOS

```bash
# Nur für Apple Silicon (M1 oder neuer): DMG herunterladen
# https://github.com/Zackriya-Solutions/meetily/releases/download/v0.5.0/meetily_0.5.0_aarch64.dmg
# DMG öffnen, Meetily in den Ordner Programme ziehen und von dort starten
```

### Windows

```powershell
# Installer herunterladen (x64, die CPU muss AVX2 können)
# https://github.com/Zackriya-Solutions/meetily/releases/download/v0.5.0/meetily_0.5.0_x64-setup.exe
# Die heruntergeladene .exe starten und dem Installer folgen
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/meetily/

[Zurück zur Liste](../README.de.md)

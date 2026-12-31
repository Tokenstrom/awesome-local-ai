# Ultimate Music Studio (YuE2 Studio)

**Musikstudio für den eigenen PC: ganze Songs mit Gesang aus Stil und Liedtext, samt editierbarer Partitur.**

Du gibst Stil und Liedtext ein, und die App erzeugt daraus lokal einen kompletten Song. Besonders: Du kannst zuerst nur die Partitur schreiben lassen und sie vor dem Erzeugen bearbeiten. Python oder Terminal brauchst du nicht, fehlende Modelle lädt die App selbst nach; die Versionen für Linux und macOS gelten noch als experimentell.

- **Niveau:** Einsteiger
- **Hardware:** GPU ab 6 GB VRAM empfohlen (NVIDIA am schnellsten, AMD/Intel experimentell) · CPU sehr langsam · 4–10 GB Speicherplatz pro Modellsatz
- **Lizenz:** App: MIT · YuE2-Modelle: CC BY-NC 4.0 mit Zusatzerlaubnis für einzelne Kreative
- **Links:** [GitHub](https://github.com/timoncool/YuE2-Studio)

## Installation

### Linux

```bash
# Experimentell, nur x86-64
# 1. .deb oder AppImage herunterladen:
#    https://github.com/timoncool/YuE2-Studio/releases/latest
# 2. Das .deb installieren – oder das AppImage ausführbar machen und starten:
chmod +x YuE2-Studio-*-linux-x86_64.AppImage
./YuE2-Studio-*-linux-x86_64.AppImage
# 3. "Create" öffnen, Modell wählen, Stil und Liedtext eingeben
```

### macOS

```bash
# Experimentell, nur Apple Silicon (kein Intel-Mac)
# 1. .dmg herunterladen:
#    https://github.com/timoncool/YuE2-Studio/releases/latest
# 2. .dmg öffnen, "YuE2 Studio.app" in "Programme" ziehen und starten
# 3. "Create" öffnen, Modell wählen, Stil und Liedtext eingeben
```

### Windows

```powershell
# Windows 10/11 (x64)
# 1. Installer (Datei endet auf _x64-setup.exe) herunterladen und ausführen:
#    https://github.com/timoncool/YuE2-Studio/releases/latest
# Alternative ohne Installation: portable ZIP entpacken und YuE2-Studio.exe starten
# 2. "Create" öffnen, Modell wählen, Stil und Liedtext eingeben
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/yue2-studio/

[Zurück zur Liste](../README.de.md)

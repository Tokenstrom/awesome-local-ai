# ACE Music V1 Flash

**Ganze Songs mit Gesang aus einer kurzen Beschreibung – lokal, schneller generiert als abgespielt.**

ACE Music V1 Flash macht aus einer Beschreibung und optionalem Liedtext komplette Songs mit Gesang oder rein instrumental, bis zu 10 Minuten lang. Es gibt eine Desktop-App für Windows, macOS und Linux und eine Weboberfläche, in der du den Song schon hörst, während er noch entsteht. Du brauchst rund 13 GB Speicherplatz und eine Grafikkarte mit mindestens 8 GB Speicher. Läuft auf NVIDIA, AMD, Apple Silicon, Vulkan oder notfalls auf der CPU.

- **Niveau:** Etwas Erfahrung
- **Hardware:** GPU ab 8 GB VRAM oder Apple Silicon · CPU möglich, aber langsam · ca. 13 GB Speicherplatz
- **Lizenz:** Apache-2.0 (Code) · Modellgewichte: ACE Music v1 Flash Community License
- **Links:** [Website](https://acemusic.ai) · [GitHub](https://github.com/ACE-Music/ACE-Music-V1-Flash)

## Installation

### Linux

```bash
# Einzeiler aus der offiziellen Anleitung (Linux x86-64): installiert das Programm acemusic, die Python-Umgebung und die passenden Modelle
curl -fsSL https://github.com/ACE-Music/ACE-Music-V1-Flash/releases/latest/download/install.sh | sh

# Alternativ die Desktop-App: ACE-Music-Linux-x86_64.AppImage von der Release-Seite laden
# https://github.com/ACE-Music/ACE-Music-V1-Flash/releases/latest

# Im Terminal einrichten und Dienst starten (Pfad zu deinem Modellordner anpassen)
acemusic setup
acemusic service start --models /path/to/models

# Song erzeugen
acemusic run "Warm jazz piano" -o piano.flac

# Dienst wieder beenden
acemusic service stop
```

### macOS

```bash
# Einzeiler aus der offiziellen Anleitung (nur Apple Silicon, nutzt MLX)
curl -fsSL https://github.com/ACE-Music/ACE-Music-V1-Flash/releases/latest/download/install.sh | sh

# Alternativ die Desktop-App: ACE-Music-macOS-arm64.dmg von der Release-Seite laden
# https://github.com/ACE-Music/ACE-Music-V1-Flash/releases/latest

# Im Terminal einrichten und Dienst starten (Pfad zu deinem Modellordner anpassen)
# Hinweis: Das Programm liegt in ~/.local/bin – das muss in deinem PATH sein
acemusic setup
acemusic service start --models /path/to/models

# Song erzeugen
acemusic run "Warm jazz piano" -o piano.flac

# Dienst wieder beenden
acemusic service stop
```

### Windows

```powershell
# Einzeiler aus der offiziellen Anleitung (PowerShell)
irm https://github.com/ACE-Music/ACE-Music-V1-Flash/releases/latest/download/install.ps1 | iex

# Alternativ die Desktop-App: ACE-Music-Windows-x64-setup.exe von der Release-Seite laden und ausführen
# https://github.com/ACE-Music/ACE-Music-V1-Flash/releases/latest
# Beim ersten Start führt dich die App durch Hardware-Erkennung und Modell-Download, dann auf "Start" klicken

# Im Terminal einrichten und Dienst starten (Pfad zu deinem Modellordner anpassen)
acemusic setup
acemusic service start --models C:\path\to\models

# Song erzeugen
acemusic run "Warm jazz piano" -o piano.flac
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/ace-music-v1-flash/

[Zurück zur Liste](../README.de.md)

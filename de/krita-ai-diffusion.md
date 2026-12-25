# Krita AI Diffusion

**KI-Plugin für das Malprogramm Krita: Objekte entfernen, Bilder erweitern und hochskalieren.**

Du markierst einen Bereich im Bild und lässt ihn von der KI füllen, erweitern oder austauschen; auch Änderungen per Textanweisung und Hochskalieren auf 4K oder 8K sind möglich. Du brauchst Krita 6 und mindestens 10 GB freien Speicherplatz, den lokalen KI-Server richtet das Plugin selbst ein. Das Besondere: Alles passiert direkt in einem vollwertigen, kostenlosen Malprogramm mit Ebenen und Auswahlwerkzeugen.

- **Niveau:** Etwas Erfahrung
- **Hardware:** GPU ab 6 GB VRAM empfohlen (Nvidia ab RTX 2060, AMD, Intel Arc ab 8 GB) · Mac ab M1 · CPU geht, ist aber sehr langsam
- **Lizenz:** GPL-3.0
- **Links:** [Website](https://docs.interstice.cloud/installation/) · [GitHub](https://github.com/Acly/krita-ai-diffusion)

## Installation

### Linux

```bash
# 1. Krita 6 als AppImage laden (nicht Flatpak, dort lassen sich manche Pakete nicht installieren):
# https://download.kde.org/stable/krita/6.0.5/krita-6.0.5-x86_64.AppImage
# 2. Plugin-ZIP herunterladen (nicht entpacken):
# https://github.com/Acly/krita-ai-diffusion/releases/latest
# 3. In Krita: Tools > Scripts > Import Python Plugin from File... und die ZIP auswählen
# 4. Plugin aktivieren, Krita neu starten und ein Dokument anlegen oder öffnen
# 5. Settings > Dockers > AI Image Generation einschalten
# 6. Im Docker auf "Configure" klicken, den lokalen Server (Local Managed Server) wählen und installieren
```

### macOS

```bash
# Lokal nur mit Apple Silicon, ab macOS 14
# 1. Krita 6 herunterladen und installieren:
# https://download.kde.org/stable/krita/6.0.5/krita-6.0.5-signed.dmg
# 2. Plugin-ZIP herunterladen (nicht entpacken):
# https://github.com/Acly/krita-ai-diffusion/releases/latest
# 3. In Krita: Tools > Scripts > Import Python Plugin from File... und die ZIP auswählen
# 4. Plugin aktivieren, Krita neu starten und ein Dokument anlegen oder öffnen
# 5. Settings > Dockers > AI Image Generation einschalten
# 6. Im Docker auf "Configure" klicken, den lokalen Server (Local Managed Server) wählen und installieren
```

### Windows

```powershell
# 1. Krita 6 direkt herunterladen und installieren (nicht die Store- oder Steam-Version):
# https://download.kde.org/stable/krita/6.0.5/krita-x64-6.0.5-setup.exe
# Hinweis: Das Krita-Team stuft Version 6 noch als experimenteller ein als 5.3.5
# 2. Plugin-ZIP herunterladen (nicht entpacken):
# https://github.com/Acly/krita-ai-diffusion/releases/latest
# 3. In Krita: Tools > Scripts > Import Python Plugin from File... und die ZIP auswählen
# 4. Plugin aktivieren, Krita neu starten und ein Dokument anlegen oder öffnen
# 5. Settings > Dockers > AI Image Generation einschalten
# 6. Im Docker auf "Configure" klicken, den lokalen Server (Local Managed Server) wählen und installieren
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/krita-ai-diffusion/

[Zurück zur Liste](../README.de.md)

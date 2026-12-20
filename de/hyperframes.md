# HyperFrames

**HeyGens Open-Source-Videobaukasten: Dein KI-Agent baut Clips aus HTML, du renderst lokal als MP4.**

HyperFrames macht aus HTML, CSS, Bildern und Animationen fertige MP4-Videos, zum Beispiel Produkt-Intros, Erklärclips oder animierte Diagramme. Am einfachsten geht das mit einem Coding-Agenten wie OpenCode oder Claude Code. Du beschreibst das Video in einem Satz, der Agent schreibt den Code, und HyperFrames rendert ihn ohne Wasserzeichen auf deinem Rechner. Du brauchst Node.js 22.19 oder neuer und FFmpeg. Die Vorschau läuft im Browser.

- **Niveau:** Fortgeschritten
- **Hardware:** CPU reicht · Node.js 22.19+ und FFmpeg nötig
- **Lizenz:** Apache-2.0
- **Links:** [Website](https://hyperframes.heygen.com) · [GitHub](https://github.com/heygen-com/hyperframes)

## Installation

### Linux

```bash
# Voraussetzung: Node.js 22.19+ und FFmpeg sind installiert
# Neues Videoprojekt anlegen
npx hyperframes init my-video
cd my-video
# Live-Vorschau im Browser öffnen
npx hyperframes preview
# Video als MP4 rendern
npx hyperframes render

# Optional: Skills für deinen KI-Agenten installieren (im Auswahlmenü "Core Skills" wählen)
npx skills add heygen-com/hyperframes
```

### macOS

```bash
# Voraussetzung: Node.js 22.19+ und FFmpeg sind installiert
# Neues Videoprojekt anlegen
npx hyperframes init my-video
cd my-video
# Live-Vorschau im Browser öffnen
npx hyperframes preview
# Video als MP4 rendern
npx hyperframes render

# Optional: Skills für deinen KI-Agenten installieren (im Auswahlmenü "Core Skills" wählen)
npx skills add heygen-com/hyperframes
```

### Windows

```powershell
# Voraussetzung: Node.js 22.19+ und FFmpeg sind installiert
# Neues Videoprojekt anlegen
npx hyperframes init my-video
cd my-video
# Live-Vorschau im Browser öffnen
npx hyperframes preview
# Video als MP4 rendern
npx hyperframes render

# Optional: Skills für deinen KI-Agenten installieren (im Auswahlmenü "Core Skills" wählen)
npx skills add heygen-com/hyperframes
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/hyperframes/

[Zurück zur Liste](../README.de.md)

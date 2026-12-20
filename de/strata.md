# Strata

**Lokale KI-Engine mit Desktop-App: Lässt auch sehr große Sprachmodelle auf deinem Gaming-PC oder Mac laufen.**

Strata ist eine kostenlose Desktop-App mit eigener Engine. Sie bringt große Mixture-of-Experts-Modelle auf normale Rechner, weil sie Grafikkarte, Arbeitsspeicher und SSD geschickt kombiniert. Beim ersten Start lädt die App die passende Engine für deine Grafikkarte. Danach wählst du ein Modell aus und chattest direkt los. Außerdem bietet Strata eine OpenAI- und Anthropic-kompatible Schnittstelle auf deinem Rechner, an die du andere Programme wie Coding-Assistenten anschließen kannst. Am einfachsten installierst du die Desktop-App von der Release-Seite (.exe, .AppImage oder .dmg), die Terminal-Befehle unten sind die Alternative.

- **Niveau:** Etwas Erfahrung
- **Hardware:** NVIDIA-RTX-, unterstützte AMD-Radeon- oder Intel-Arc-GPU (Arc nur unter Linux) bzw. Apple-Silicon-Mac ab macOS 15 · wie viel VRAM und RAM du brauchst, hängt vom Modell ab · SSD empfohlen
- **Lizenz:** MIT
- **Links:** [Website](https://github.com/Niko1221/Strata) · [GitHub](https://github.com/Niko1221/Strata)

## Installation

### Linux

```bash
# Einfachster Weg: AppImage von https://github.com/Niko1221/Strata/releases/latest laden und starten
# Alternativ die Terminal-App installieren (offizielles Installationsskript):
curl -fsSL --connect-timeout 15 --max-time 120 https://github.com/Niko1221/Strata/releases/latest/download/install.sh -o install.sh && sh install.sh
# Strata starten (zeigt mit --plan vorher, was noch fehlt)
strata launch
```

### macOS

```bash
# Nur Apple Silicon ab macOS 15: .dmg von https://github.com/Niko1221/Strata/releases/latest laden und Strata in den Programme-Ordner ziehen
# Alternativ die Terminal-App installieren:
curl -fsSL --connect-timeout 15 --max-time 120 https://github.com/Niko1221/Strata/releases/latest/download/install.sh -o install.sh && sh install.sh
# Strata starten (falls der Befehl nicht gefunden wird: ~/.local/bin/strata)
strata launch
```

### Windows

```powershell
# Einfachster Weg: Setup-.exe von https://github.com/Niko1221/Strata/releases/latest laden und ausführen
# Alternativ die Terminal-App in PowerShell installieren:
irm -TimeoutSec 120 https://github.com/Niko1221/Strata/releases/latest/download/install.ps1 | iex
# Danach ein neues Terminal öffnen und Strata starten
strata launch
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/strata/

[Zurück zur Liste](../README.de.md)

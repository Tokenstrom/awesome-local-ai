# ComfyUI

**Das Profi-Werkzeug für Bild- und Video-KI – mit fertigen Vorlagen.**

ComfyUI ist die meistgenutzte Oberfläche für Stable Diffusion, FLUX, Wan und Co. Über *Workflow → Vorlagen* startest du fertige Abläufe für Bilder, Videos und Bearbeitung, fehlende Modelle lädt es auf Nachfrage.

- **Niveau:** Etwas Erfahrung
- **Hardware:** NVIDIA-GPU ab 8 GB empfohlen, Apple Silicon geht auch
- **Lizenz:** GPL-3.0
- **Links:** [Website](https://www.comfy.org) · [GitHub](https://github.com/Comfy-Org/ComfyUI)

## Installation

### Linux

```bash
# Einmalig: uv installieren (Paketmanager für Python, braucht kein sudo)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uv venv --python 3.12 ~/ki/comfy-env && source ~/ki/comfy-env/bin/activate
uv pip install comfy-cli
comfy --skip-prompt --workspace ~/ki/ComfyUI install --nvidia
comfy --workspace ~/ki/ComfyUI launch
# dann im Browser: http://127.0.0.1:8188
# Später wieder starten: source ~/ki/comfy-env/bin/activate && comfy --workspace ~/ki/ComfyUI launch
```

### macOS

```bash
# Am einfachsten: Desktop-App von https://www.comfy.org/download
# Oder im Terminal:
# Einmalig: uv installieren (Paketmanager für Python, braucht kein sudo)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uv venv --python 3.12 ~/ki/comfy-env && source ~/ki/comfy-env/bin/activate
uv pip install comfy-cli
comfy --skip-prompt --workspace ~/ki/ComfyUI install --m-series
comfy --workspace ~/ki/ComfyUI launch
# dann im Browser: http://127.0.0.1:8188
```

### Windows

```powershell
# Desktop-App mit Installer: https://www.comfy.org/download
# Beim Einrichten "NVIDIA" wählen. Modelle liegen danach in Dokumente\ComfyUI\models
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/comfyui/

[Zurück zur Liste](../README.de.md)

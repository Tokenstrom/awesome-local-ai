# ComfyUI

**The pro tool for image and video AI — with ready-made templates.**

ComfyUI is the most widely used interface for Stable Diffusion, FLUX, Wan and the like. Under *Workflow → Templates* you can launch ready-made workflows for images, video and editing, and it downloads any missing models when you ask it to.

- **Level:** Some experience
- **Hardware:** NVIDIA GPU with 8 GB or more recommended; Apple Silicon works too
- **License:** GPL-3.0
- **Links:** [Website](https://www.comfy.org) · [GitHub](https://github.com/Comfy-Org/ComfyUI)

## Install

### Linux

```bash
# One-time setup: install uv (a Python package manager, no sudo needed)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uv venv --python 3.12 ~/ki/comfy-env && source ~/ki/comfy-env/bin/activate
uv pip install comfy-cli
comfy --skip-prompt --workspace ~/ki/ComfyUI install --nvidia
comfy --workspace ~/ki/ComfyUI launch
# then open in your browser: http://127.0.0.1:8188
# To start it again later: source ~/ki/comfy-env/bin/activate && comfy --workspace ~/ki/ComfyUI launch
```

### macOS

```bash
# Easiest option: the desktop app from https://www.comfy.org/download
# Or in the terminal:
# One-time setup: install uv (a Python package manager, no sudo needed)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uv venv --python 3.12 ~/ki/comfy-env && source ~/ki/comfy-env/bin/activate
uv pip install comfy-cli
comfy --skip-prompt --workspace ~/ki/ComfyUI install --m-series
comfy --workspace ~/ki/ComfyUI launch
# then open in your browser: http://127.0.0.1:8188
```

### Windows

```powershell
# Desktop app with installer: https://www.comfy.org/download
# Choose "NVIDIA" during setup. Your models will then live in Documents\ComfyUI\models
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/comfyui/

[Back to the list](../README.md)

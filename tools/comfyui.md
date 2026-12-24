# ComfyUI

**The pro tool for image and video AI – with ready-made templates.**

ComfyUI is the most widely used interface for Stable Diffusion, FLUX, Wan and friends. Under *Workflow → Templates* you can launch ready-made workflows for images, videos and editing, and it downloads missing models on request.

- **Level:** Some experience
- **Hardware:** NVIDIA GPU with 8 GB or more recommended, Apple Silicon works too
- **License:** GPL-3.0
- **Links:** [Website](https://www.comfy.org) · [GitHub](https://github.com/Comfy-Org/ComfyUI)

## Install

### Linux

```bash
# One-time step: install uv (Python package manager, no sudo needed)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uv venv --python 3.12 ~/ki/comfy-env && source ~/ki/comfy-env/bin/activate
uv pip install comfy-cli
comfy --skip-prompt --workspace ~/ki/ComfyUI install --nvidia
comfy --workspace ~/ki/ComfyUI launch
# then in your browser: http://127.0.0.1:8188
# To start it again later: source ~/ki/comfy-env/bin/activate && comfy --workspace ~/ki/ComfyUI launch
```

### macOS

```bash
# Easiest option: the desktop app from https://www.comfy.org/download
# Or in the terminal:
# One-time step: install uv (Python package manager, no sudo needed)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uv venv --python 3.12 ~/ki/comfy-env && source ~/ki/comfy-env/bin/activate
uv pip install comfy-cli
comfy --skip-prompt --workspace ~/ki/ComfyUI install --m-series
comfy --workspace ~/ki/ComfyUI launch
# then in your browser: http://127.0.0.1:8188
```

### Windows

```powershell
# Desktop app with installer: https://www.comfy.org/download
# Choose "NVIDIA" during setup. Models are then stored in Documents\ComfyUI\models
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/comfyui/

[Back to the list](../README.md)

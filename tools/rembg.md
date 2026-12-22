# rembg

**Automatically remove the background from photos.**

rembg cuts out people, products and animals and saves them as a PNG with a transparent background. It even runs without a graphics card.

- **Level:** Beginner
- **Hardware:** CPU is enough
- **License:** MIT
- **Links:** [GitHub](https://github.com/danielgatis/rembg)

[Try it in Google Colab (free GPU)](https://colab.research.google.com/github/tokenstrom/awesome-local-ai/blob/main/colab/rembg.ipynb)

## Install

### Linux

```bash
# One-time setup: install uv (Python package manager, no sudo needed)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uvx --python 3.12 --from "rembg[cpu,cli]" rembg i -m birefnet-general foto.jpg foto_freigestellt.png
# Result: foto_freigestellt.png with a transparent background (first run downloads a model of about 1 GB)
```

### macOS

```bash
# One-time setup: install uv (Python package manager, no sudo needed)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uvx --python 3.12 --from "rembg[cpu,cli]" rembg i -m birefnet-general foto.jpg foto_freigestellt.png
# Result: foto_freigestellt.png with a transparent background (first run downloads a model of about 1 GB)
```

### Windows

```powershell
# One-time setup: install uv (Python package manager)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
$env:Path = "$HOME\.local\bin;$env:Path"
uvx --python 3.12 --from "rembg[cpu,cli]" rembg i -m birefnet-general foto.jpg foto_freigestellt.png
# Result: foto_freigestellt.png with a transparent background (first run downloads a model of about 1 GB)
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/rembg/

[Back to the list](../README.md)

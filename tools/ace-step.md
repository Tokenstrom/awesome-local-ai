# ACE-Step 1.5

**Generate complete songs with vocals from a text prompt.**

ACE-Step creates music in many styles, including vocals and your own lyrics. You control it through a web interface in your browser.

- **Level:** Some experience
- **Hardware:** NVIDIA GPU recommended, XL models need 12 GB VRAM or more
- **License:** MIT
- **Links:** [GitHub](https://github.com/ace-step/ACE-Step-1.5)

## Install

### Linux

```bash
# One-time setup: install uv (package manager for Python, no sudo needed)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
git clone https://github.com/ace-step/ACE-Step-1.5.git && cd ACE-Step-1.5
uv sync
uv run acestep
# The first start downloads the models (several GB). Then open in your browser: http://localhost:7860
```

### macOS

```bash
# Ready-made package: see "MacOS users" at https://github.com/ace-step/ACE-Step-1.5
```

### Windows

```powershell
# Ready-made package, no installation needed (2.4 GB): https://files.acemusic.ai/acemusic/win/ACE-Step-1.5.7z
# Extract it with 7-Zip and follow the installation notes in the package
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/ace-step/

[Back to the list](../README.md)

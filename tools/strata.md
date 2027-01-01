# Strata

**Local AI engine with a desktop app: runs even very large language models on your gaming PC or Mac.**

Strata is a free desktop app with its own engine. It brings large mixture-of-experts models to ordinary computers by cleverly combining graphics card, RAM and SSD. On first launch, the app downloads the right engine for your graphics card. Then you pick a model and start chatting. Strata also provides an OpenAI- and Anthropic-compatible API on your computer that you can connect other programs to, such as coding assistants. The easiest way to install it is the desktop app from the release page (.exe, .AppImage or .dmg); the terminal commands below are the alternative.

- **Level:** Some experience
- **Hardware:** NVIDIA RTX, supported AMD Radeon or Intel Arc GPU (Arc on Linux only), or an Apple Silicon Mac with macOS 15 or later · VRAM and RAM requirements depend on the model · SSD recommended
- **License:** MIT
- **Links:** [Website](https://github.com/Niko1221/Strata) · [GitHub](https://github.com/Niko1221/Strata)

## Install

### Linux

```bash
# Easiest way: download the AppImage from https://github.com/Niko1221/Strata/releases/latest and launch it
# Alternatively, install the terminal app (official install script):
curl -fsSL --connect-timeout 15 --max-time 120 https://github.com/Niko1221/Strata/releases/latest/download/install.sh -o install.sh && sh install.sh
# Launch Strata (add --plan to see what's still missing first)
strata launch
```

### macOS

```bash
# Apple Silicon with macOS 15 or later only: download the .dmg from https://github.com/Niko1221/Strata/releases/latest and drag Strata to the Applications folder
# Alternatively, install the terminal app:
curl -fsSL --connect-timeout 15 --max-time 120 https://github.com/Niko1221/Strata/releases/latest/download/install.sh -o install.sh && sh install.sh
# Launch Strata (if the command isn't found: ~/.local/bin/strata)
strata launch
```

### Windows

```powershell
# Easiest way: download the setup .exe from https://github.com/Niko1221/Strata/releases/latest and run it
# Alternatively, install the terminal app in PowerShell:
irm -TimeoutSec 120 https://github.com/Niko1221/Strata/releases/latest/download/install.ps1 | iex
# Then open a new terminal and launch Strata
strata launch
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/strata/

[Back to the list](../README.md)

# Krita AI Diffusion

**AI plugin for the painting app Krita: remove objects, extend images and upscale them.**

Select an area of your image and let the AI fill, extend or replace it; you can also make changes with text instructions and upscale to 4K or 8K. You need Krita 6 and at least 10 GB of free disk space; the plugin sets up the local AI server itself. What makes it special: everything happens right inside a full-featured, free painting app with layers and selection tools.

- **Level:** Some experience
- **Hardware:** GPU with 6 GB+ VRAM recommended (Nvidia RTX 2060 or newer, AMD, Intel Arc with 8 GB+) · Mac with M1 or newer · CPU works but is very slow
- **License:** GPL-3.0
- **Links:** [Website](https://docs.interstice.cloud/installation/) · [GitHub](https://github.com/Acly/krita-ai-diffusion)

## Install

### Linux

```bash
# 1. Download Krita 6 as an AppImage (not Flatpak, where some packages can't be installed):
# https://download.kde.org/stable/krita/6.0.5/krita-6.0.5-x86_64.AppImage
# 2. Download the plugin ZIP (don't unpack it):
# https://github.com/Acly/krita-ai-diffusion/releases/latest
# 3. In Krita: Tools > Scripts > Import Python Plugin from File... and select the ZIP
# 4. Enable the plugin, restart Krita and create or open a document
# 5. Turn on Settings > Dockers > AI Image Generation
# 6. Click "Configure" in the docker, choose the local server (Local Managed Server) and install it
```

### macOS

```bash
# Runs locally on Apple Silicon only, macOS 14 or later
# 1. Download and install Krita 6:
# https://download.kde.org/stable/krita/6.0.5/krita-6.0.5-signed.dmg
# 2. Download the plugin ZIP (don't unpack it):
# https://github.com/Acly/krita-ai-diffusion/releases/latest
# 3. In Krita: Tools > Scripts > Import Python Plugin from File... and select the ZIP
# 4. Enable the plugin, restart Krita and create or open a document
# 5. Turn on Settings > Dockers > AI Image Generation
# 6. Click "Configure" in the docker, choose the local server (Local Managed Server) and install it
```

### Windows

```powershell
# 1. Download and install Krita 6 directly (not the Store or Steam version):
# https://download.kde.org/stable/krita/6.0.5/krita-x64-6.0.5-setup.exe
# Note: The Krita team still considers version 6 more experimental than 5.3.5
# 2. Download the plugin ZIP (don't unpack it):
# https://github.com/Acly/krita-ai-diffusion/releases/latest
# 3. In Krita: Tools > Scripts > Import Python Plugin from File... and select the ZIP
# 4. Enable the plugin, restart Krita and create or open a document
# 5. Turn on Settings > Dockers > AI Image Generation
# 6. Click "Configure" in the docker, choose the local server (Local Managed Server) and install it
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/krita-ai-diffusion/

[Back to the list](../README.md)

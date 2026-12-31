# FreeVideo

**Generates AI video clips with MiniMax H3 on your own computer, with as little as 8 GB of VRAM.**

FreeVideo is a launcher for the MiniMax H3 video model, which it runs in a fast 8-step version. The installer automatically sets up ComfyUI, the required extensions and the models, then opens an interface in your browser. On Windows, all it takes is a double-click on an .exe file. There's an AppImage for Linux and a preview version for Apple silicon Macs. The videos measure about 768 pixels on the short edge.

- **Level:** Beginner
- **Hardware:** NVIDIA GPU with 8 GB+ VRAM + 16 GB RAM · Mac with Apple silicon (preview version, tested with 24 GB)
- **License:** Apache 2.0 (code) · MiniMax H3 Community License (model, with usage restrictions)
- **Links:** [Website](https://comfyui-wiki.com/en/news/2026-10-04-freevideo-h3) · [GitHub](https://github.com/FlashML-org/FreeVideo)

## Install

### Linux

```bash
# Option 1: download the AppImage, make it executable and run it
wget https://github.com/FlashML-org/FreeVideo/releases/latest/download/FreeVideo-Linux-x86_64.AppImage
chmod +x FreeVideo-Linux-x86_64.AppImage
./FreeVideo-Linux-x86_64.AppImage

# Option 2: install in the terminal or on a server
git clone https://github.com/FlashML-org/FreeVideo.git && cd FreeVideo
./setup.sh

# Option 3: already have ComfyUI? Add it as a custom node
cd ComfyUI/custom_nodes
git clone https://github.com/FlashML-org/FreeVideo.git
```

### macOS

```bash
# Apple silicon only, preview version:
# 1. Download FreeVideo-Mac-arm64.dmg:
#    https://github.com/FlashML-org/FreeVideo/releases/latest/download/FreeVideo-Mac-arm64.dmg
# 2. Drag FreeVideo.app to the "Applications" folder
# 3. Open it and click "Install & launch"
# The app isn't notarized yet, so macOS blocks it on first launch.
# See docs/Mac.md in the repository for how to allow it.
```

### Windows

```powershell
# No terminal needed:
# 1. Download FreeVideo.exe:
#    https://github.com/FlashML-org/FreeVideo/releases/latest/download/FreeVideo.exe
# 2. Run it, then select a ComfyUI folder or let it install a new one
# 3. Click "Install & launch"
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/freevideo/

[Back to the list](../README.md)

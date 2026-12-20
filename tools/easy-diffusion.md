# Easy Diffusion

**Generate images from text with a one-click installer – controlled from your browser, fully offline on your machine.**

Easy Diffusion turns text descriptions into images without any cloud. You use it through a clean interface in your browser. The installer downloads everything it needs on its own, so there's no Python setup for you to deal with. The new v4 engine is built on stable-diffusion.cpp and can run current models like Flux 1 and 2, Z-Image, Lumina and quantized variants – even on weaker graphics cards or CPU-only.

- **Level:** Beginner
- **Hardware:** CPU works (slowly) · NVIDIA/AMD GPU with 2 GB VRAM or more, or Apple M1–M4 · at least 8 GB RAM, 25 GB free disk space
- **License:** MIT-like with usage restrictions (CreativeML Open RAIL-M)
- **Links:** [Website](https://easydiffusion.github.io/) · [GitHub](https://github.com/easydiffusion/easydiffusion)

## Install

### Linux

```bash
# Download Easy-Diffusion-Linux.zip
wget https://github.com/easydiffusion/easydiffusion/releases/latest/download/Easy-Diffusion-Linux.zip
# Extract and change into the folder
unzip Easy-Diffusion-Linux.zip
cd easy-diffusion
# Start – on first run everything needed gets installed, then the interface opens in your browser
./start.sh
# Alternatively: bash start.sh
```

### macOS

```bash
# Download Easy-Diffusion-Mac.zip (Apple M1–M4 or Intel Mac with AMD graphics)
curl -LO https://github.com/easydiffusion/easydiffusion/releases/latest/download/Easy-Diffusion-Mac.zip
# Extract and change into the folder
unzip Easy-Diffusion-Mac.zip
cd easy-diffusion
# Start – the interface then opens in your browser
./start.sh
# Alternatively: bash start.sh
```

### Windows

```powershell
# Download and run the installer:
# https://github.com/easydiffusion/easydiffusion/releases/latest/download/Easy-Diffusion-Windows.exe
# On Windows 10, install directly at the top level of a drive, e.g. C:\EasyDiffusion (otherwise you'll run into problems with overly long paths)
# If SmartScreen warns you: "More info" -> "Run anyway"
# Then launch "Easy Diffusion" from the Start menu or the desktop shortcut
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/easy-diffusion/

[Back to the list](../README.md)

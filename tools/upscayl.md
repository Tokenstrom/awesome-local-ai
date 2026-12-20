# Upscayl

**Upscale and sharpen photos with AI – as a regular desktop app.**

Upscayl enlarges blurry or small images by 4x to 16x. Just drag in an image, pick a model, and you're done.

- **Level:** Beginner
- **Hardware:** GPU with Vulkan support (almost any graphics card)
- **License:** AGPL-3.0
- **Links:** [Website](https://upscayl.org) · [GitHub](https://github.com/upscayl/upscayl)

## Install

### Linux

```bash
# Set up Flatpak (Ubuntu/Debian; it's already included on Fedora and Linux Mint):
sudo apt install -y flatpak
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install -y --user flathub org.upscayl.Upscayl
flatpak run org.upscayl.Upscayl
# After the first run, you'll also find it in the app menu
```

### macOS

```bash
# Download the app: https://upscayl.org (Download → macOS), drag it into "Applications" and launch it
```

### Windows

```powershell
winget install Upscayl.Upscayl
# or get the installer from https://upscayl.org
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/upscayl/

[Back to the list](../README.md)

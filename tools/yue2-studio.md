# Ultimate Music Studio (YuE2 Studio)

**A music studio for your own PC: full songs with vocals from a style and lyrics, complete with an editable score.**

Enter a style and lyrics, and the app generates a complete song from them locally. What makes it special: you can have it write just the score first and edit it before generating the song. You don't need Python or a terminal, and the app downloads any missing models itself. The Linux and macOS versions are still considered experimental.

- **Level:** Beginner
- **Hardware:** GPU with 6 GB VRAM or more recommended (NVIDIA fastest, AMD/Intel experimental) · CPU very slow · 4–10 GB of storage per model set
- **License:** App: MIT · YuE2 models: CC BY-NC 4.0 with additional permission for individual creators
- **Links:** [GitHub](https://github.com/timoncool/YuE2-Studio)

## Install

### Linux

```bash
# Experimental, x86-64 only
# 1. Download the .deb or AppImage:
#    https://github.com/timoncool/YuE2-Studio/releases/latest
# 2. Install the .deb – or make the AppImage executable and launch it:
chmod +x YuE2-Studio-*-linux-x86_64.AppImage
./YuE2-Studio-*-linux-x86_64.AppImage
# 3. Open "Create", choose a model, enter a style and lyrics
```

### macOS

```bash
# Experimental, Apple silicon only (no Intel Macs)
# 1. Download the .dmg:
#    https://github.com/timoncool/YuE2-Studio/releases/latest
# 2. Open the .dmg, drag "YuE2 Studio.app" into "Applications" and launch it
# 3. Open "Create", choose a model, enter a style and lyrics
```

### Windows

```powershell
# Windows 10/11 (x64)
# 1. Download and run the installer (file name ends in _x64-setup.exe):
#    https://github.com/timoncool/YuE2-Studio/releases/latest
# Alternative without installation: unpack the portable ZIP and launch YuE2-Studio.exe
# 2. Open "Create", choose a model, enter a style and lyrics
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/yue2-studio/

[Back to the list](../README.md)

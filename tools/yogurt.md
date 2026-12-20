# Yogurt

**A desktop app that records, transcribes and summarizes your video calls locally – no cloud, no subscription.**

Yogurt records meetings from Zoom, Teams or Meet, transcribes them live (99 languages) and creates a summary afterwards. Speech recognition and the language model run entirely on your machine. You can search past meetings, ask questions across multiple meetings and export notes as Markdown. On first launch, the app downloads a notes model (about 5 GB) and then a larger one (14 GB or more).

- **Level:** Beginner
- **Hardware:** at least 8 GB RAM · Mac with Apple Silicon only (macOS 14.4+) · about 20 GB free disk space for the models
- **License:** MIT
- **Links:** [Website](https://yogurt.so) · [GitHub](https://github.com/FrigadeHQ/yogurt)

## Install

### Linux

```bash
# Download the AppImage (x64, Ubuntu 22.04 or newer)
wget https://github.com/FrigadeHQ/yogurt/releases/latest/download/Yogurt-linux-x86_64.AppImage
# make it executable and launch it
chmod +x Yogurt-linux-x86_64.AppImage
./Yogurt-linux-x86_64.AppImage
```

### macOS

```bash
# Download and open the DMG for Apple Silicon (macOS 14.4+)
curl -LO https://github.com/FrigadeHQ/yogurt/releases/latest/download/Yogurt-mac-arm64.dmg
open Yogurt-mac-arm64.dmg
# then drag Yogurt into the Applications folder
```

### Windows

```powershell
# Download and run the installer (Windows 10 version 2004+, x64)
Invoke-WebRequest -Uri https://github.com/FrigadeHQ/yogurt/releases/latest/download/Yogurt-windows-x64.exe -OutFile Yogurt-windows-x64.exe
.\Yogurt-windows-x64.exe
# If SmartScreen warns you: click "More info", then "Run anyway"
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/yogurt/

[Back to the list](../README.md)

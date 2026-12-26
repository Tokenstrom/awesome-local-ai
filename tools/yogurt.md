# Yogurt

**Desktop app that records, transcribes and summarizes video calls locally, with no cloud and no subscription.**

Yogurt records meetings from Zoom, Teams or Meet, transcribes them live (99 languages, including German) and then creates a summary. Speech recognition and the language model run entirely on your machine. You can search old meetings, ask questions across multiple meetings and export notes as Markdown. On first launch, the app downloads a notes model (about 5 GB), followed by a larger one (14 GB or more).

- **Level:** Beginner
- **Hardware:** at least 8 GB RAM · Mac: Apple Silicon only (macOS 14.4+) · about 20 GB of free storage for the models
- **License:** MIT
- **Links:** [Website](https://yogurt.so) · [GitHub](https://github.com/FrigadeHQ/yogurt)

## Install

### Linux

```bash
# Download the AppImage (x64, Ubuntu 22.04 or later)
wget https://github.com/FrigadeHQ/yogurt/releases/latest/download/Yogurt-linux-x86_64.AppImage
# Make it executable and launch it
chmod +x Yogurt-linux-x86_64.AppImage
./Yogurt-linux-x86_64.AppImage
```

### macOS

```bash
# Download and open the DMG for Apple Silicon (macOS 14.4+)
curl -LO https://github.com/FrigadeHQ/yogurt/releases/latest/download/Yogurt-mac-arm64.dmg
open Yogurt-mac-arm64.dmg
# Then drag Yogurt into the Applications folder
```

### Windows

```powershell
# Download the installer (Windows 10 version 2004+, x64) and run it
Invoke-WebRequest -Uri https://github.com/FrigadeHQ/yogurt/releases/latest/download/Yogurt-windows-x64.exe -OutFile Yogurt-windows-x64.exe
.\Yogurt-windows-x64.exe
# If SmartScreen shows a warning: click “More info” and then “Run anyway”
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/yogurt/

[Back to the list](../README.md)

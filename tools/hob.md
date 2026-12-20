# Hob

**Desktop app for local AI: picks the right model for you, chats offline and works with PDFs and files.**

On first launch, Hob checks your RAM and graphics card, then downloads a suitable open model (e.g. Gemma, Qwen or gpt-oss) and sets everything up on its own. From there you chat offline, have documents summarized, fill in PDFs, analyze images, or crunch spreadsheets with code running in a sandbox. You share folders selectively, and Hob asks before changing any file. No account needed, and no telemetry.

- **Level:** Beginner
- **Hardware:** 8 GB RAM minimum (16 GB recommended, 32 GB+ for the best models) · 10–25 GB free storage · Mac with Apple silicon only
- **License:** MIT
- **Links:** [Website](https://hob.chat) · [GitHub](https://github.com/FrigadeHQ/hob)

## Install

### Linux

```bash
# Download the AppImage as described in the README
wget https://github.com/FrigadeHQ/hob/releases/latest/download/Hob-linux-x86_64.AppImage
# make it executable and launch it
chmod +x Hob-linux-x86_64.AppImage
./Hob-linux-x86_64.AppImage
```

### macOS

```bash
# Download and open the DMG for Apple silicon Macs, then drag Hob into your Applications folder
curl -LO https://github.com/FrigadeHQ/hob/releases/latest/download/Hob-mac-arm64.dmg
open Hob-mac-arm64.dmg
```

### Windows

```powershell
# Download and run the installer
# (if SmartScreen warns you, click "More info" → "Run anyway")
Invoke-WebRequest -Uri https://github.com/FrigadeHQ/hob/releases/latest/download/Hob-windows-x64.exe -OutFile Hob-windows-x64.exe
.\Hob-windows-x64.exe
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/hob/

[Back to the list](../README.md)

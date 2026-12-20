# Meetily

**A meeting assistant that records your calls, transcribes them locally and writes you a summary**

Meetily records your microphone and system audio during online meetings and transcribes them right on your computer with Whisper or Parakeet. A local model (built-in or via Ollama) then writes a summary. If you prefer, you can use a cloud provider for the summary, but only the text leaves your machine. You can also import existing audio files. You install the desktop app like any other program, no coding skills needed.

- **Level:** Beginner
- **Hardware:** CPU is enough (Windows: x64 with AVX2) · Apple Silicon or a GPU makes it faster
- **License:** MIT
- **Links:** [Website](https://meetily.ai) · [GitHub](https://github.com/Zackriya-Solutions/meetily)

## Install

### Linux

```bash
# One-line installer (installs the .deb package, requires x86_64 and glibc 2.35 or newer)
curl -fsSL https://raw.githubusercontent.com/Zackriya-Solutions/meetily/main/scripts/install-linux.sh | sh

# Alternative: install the AppImage instead of the .deb
curl -fsSL https://raw.githubusercontent.com/Zackriya-Solutions/meetily/main/scripts/install-linux.sh | sh -s -- --appimage

# Or manually: download and install the .deb
wget https://github.com/Zackriya-Solutions/meetily/releases/download/v0.5.0/meetily_0.5.0_amd64.deb
sudo apt install ./meetily_0.5.0_amd64.deb
```

### macOS

```bash
# Apple Silicon only (M1 or newer): download the DMG
# https://github.com/Zackriya-Solutions/meetily/releases/download/v0.5.0/meetily_0.5.0_aarch64.dmg
# Open the DMG, drag Meetily into the Applications folder and launch it from there
```

### Windows

```powershell
# Download the installer (x64, your CPU must support AVX2)
# https://github.com/Zackriya-Solutions/meetily/releases/download/v0.5.0/meetily_0.5.0_x64-setup.exe
# Run the downloaded .exe and follow the installer
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/meetily/

[Back to the list](../README.md)

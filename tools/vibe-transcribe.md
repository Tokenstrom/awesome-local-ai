# Vibe

**A desktop app that transcribes audio and video offline, with subtitles, speaker detection and translation.**

Vibe turns recordings, interviews and videos into text or subtitles (SRT, for example). It works with Whisper, Parakeet and Nemotron models, handles whole batches of files and can also capture system audio and your microphone. Everything runs locally, with optional GPU acceleration for NVIDIA, AMD and Intel. Summaries can optionally run locally via Ollama. All you need is the installer.

- **Level:** Beginner
- **Hardware:** CPU is enough · GPU (NVIDIA/AMD/Intel) or Apple Silicon is much faster
- **License:** MIT
- **Links:** [Website](https://thewh1teagle.github.io/vibe/) · [GitHub](https://github.com/thewh1teagle/vibe)

## Install

### Linux

```bash
# Ubuntu/Debian/Mint: download and install the .deb package of the current version
wget https://github.com/thewh1teagle/vibe/releases/download/v3.3.8/vibe_3.3.8_amd64.deb
sudo apt install ./vibe_3.3.8_amd64.deb
# Fedora: use the RPM package instead
wget https://github.com/thewh1teagle/vibe/releases/download/v3.3.8/vibe-3.3.8-1.x86_64.rpm
sudo dnf install ./vibe-3.3.8-1.x86_64.rpm
# Then launch Vibe from the application menu and download a model on first start
```

### macOS

```bash
# Download the right DMG from https://github.com/thewh1teagle/vibe/releases/latest:
# Apple Silicon: vibe_3.3.8_aarch64.dmg · Intel Mac: vibe_3.3.8_x64.dmg
# Open the DMG and drag Vibe into the Applications folder
```

### Windows

```powershell
# Download and run the installer (PowerShell)
Invoke-WebRequest -Uri https://github.com/thewh1teagle/vibe/releases/download/v3.3.8/vibe_3.3.8_x64-setup.exe -OutFile vibe-setup.exe
.\vibe-setup.exe
# Then open Vibe from the Start menu
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/vibe-transcribe/

[Back to the list](../README.md)

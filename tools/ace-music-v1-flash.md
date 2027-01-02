# ACE Music V1 Flash

**Full songs with vocals from a short description – running locally and generated faster than they play.**

ACE Music V1 Flash turns a description and optional lyrics into complete songs, with vocals or purely instrumental, up to 10 minutes long. There's a desktop app for Windows, macOS and Linux, plus a web interface that lets you listen to the song while it's still being generated. You need around 13 GB of disk space and a graphics card with at least 8 GB of memory. It runs on NVIDIA, AMD, Apple Silicon, Vulkan or, if need be, on the CPU.

- **Level:** Some experience
- **Hardware:** GPU with 8 GB VRAM or more, or Apple Silicon · CPU possible but slow · approx. 13 GB disk space
- **License:** Apache-2.0 (code) · Model weights: ACE Music v1 Flash Community License
- **Links:** [Website](https://acemusic.ai) · [GitHub](https://github.com/ACE-Music/ACE-Music-V1-Flash)

## Install

### Linux

```bash
# One-liner from the official guide (Linux x86-64): installs the acemusic program, the Python environment and the right models
curl -fsSL https://github.com/ACE-Music/ACE-Music-V1-Flash/releases/latest/download/install.sh | sh

# Or get the desktop app: download ACE-Music-Linux-x86_64.AppImage from the release page
# https://github.com/ACE-Music/ACE-Music-V1-Flash/releases/latest

# Set up in the terminal and start the service (change the path to your model folder)
acemusic setup
acemusic service start --models /path/to/models

# Generate a song
acemusic run "Warm jazz piano" -o piano.flac

# Stop the service again
acemusic service stop
```

### macOS

```bash
# One-liner from the official guide (Apple Silicon only, uses MLX)
curl -fsSL https://github.com/ACE-Music/ACE-Music-V1-Flash/releases/latest/download/install.sh | sh

# Or get the desktop app: download ACE-Music-macOS-arm64.dmg from the release page
# https://github.com/ACE-Music/ACE-Music-V1-Flash/releases/latest

# Set up in the terminal and start the service (change the path to your model folder)
# Note: the program is installed in ~/.local/bin – this must be in your PATH
acemusic setup
acemusic service start --models /path/to/models

# Generate a song
acemusic run "Warm jazz piano" -o piano.flac

# Stop the service again
acemusic service stop
```

### Windows

```powershell
# One-liner from the official guide (PowerShell)
irm https://github.com/ACE-Music/ACE-Music-V1-Flash/releases/latest/download/install.ps1 | iex

# Or get the desktop app: download ACE-Music-Windows-x64-setup.exe from the release page and run it
# https://github.com/ACE-Music/ACE-Music-V1-Flash/releases/latest
# On first launch, the app walks you through hardware detection and the model download, then click "Start"

# Set up in the terminal and start the service (change the path to your model folder)
acemusic setup
acemusic service start --models C:\path\to\models

# Generate a song
acemusic run "Warm jazz piano" -o piano.flac
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/ace-music-v1-flash/

[Back to the list](../README.md)

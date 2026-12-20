# Buzz

**Transcribe audio and video with a click – as a regular desktop app.**

Buzz uses Whisper to transcribe interviews, voice messages or videos and generate subtitles. Everything stays on your computer.

- **Level:** Beginner
- **Hardware:** CPU is enough, GPU is faster
- **License:** MIT
- **Links:** [GitHub](https://github.com/chidiwilliams/buzz)

## Install

### Linux

```bash
# Set up Flatpak (Ubuntu/Debian; Fedora and Linux Mint already have it):
sudo apt install -y flatpak
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install -y --user flathub io.github.chidiwilliams.Buzz
flatpak run io.github.chidiwilliams.Buzz
```

### macOS

```bash
# Download the .dmg (Apple Silicon): https://sourceforge.net/projects/buzz-captions/files/
```

### Windows

```powershell
# Download the installer: https://sourceforge.net/projects/buzz-captions/files/
# Warning on launch: "More info" → "Run anyway"
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/buzz/

[Back to the list](../README.md)

# VoiceStudio

**A local ElevenLabs alternative: clone voices, make audiobooks and dub videos, all on your own machine**

VoiceStudio puts text-to-speech, voice cloning and voice design, video dubbing, dictation, transcription and audiobook creation into one desktop app. The project says it supports 646 languages, German among them. You download models through the built-in Model Manager, which also shows you each model's license. You don't need an account. Pro and Cloud features are optional paid extras, and you don't need them to use the app locally.

- **Level:** Beginner
- **Hardware:** CPU works (slower) · NVIDIA GPU or Apple Silicon (M-series chip) is much faster
- **License:** AGPL-3.0 (app), models have their own licenses
- **Links:** [Website](https://voicestudio.sh) · [GitHub](https://github.com/debpalash/VoiceStudio)

## Install

### Linux

```bash
# Download and run the official install script
curl -fsSL https://voicestudio.sh/install | sh

# Alternative: download the .deb package from the releases page and install it
# https://github.com/debpalash/VoiceStudio/releases/latest
sudo apt install ./VoiceStudio-*-linux-x64.deb
```

### macOS

```bash
# Install via Homebrew (Apple Silicon, macOS 13.3 or later)
brew tap debpalash/tap
brew trust --cask debpalash/tap/voicestudio
brew install --cask debpalash/tap/voicestudio

# Alternative: one-line install script
curl -fsSL https://voicestudio.sh/install | sh
```

### Windows

```powershell
# Run in PowerShell: downloads and installs VoiceStudio
irm https://voicestudio.sh/install.ps1 | iex
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/voicestudio/

[Back to the list](../README.md)

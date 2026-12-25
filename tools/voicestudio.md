# VoiceStudio

**A local ElevenLabs alternative: clone voices, create audiobooks and dub videos, all on your own machine**

VoiceStudio combines text-to-speech, voice cloning and voice design, video dubbing, dictation, transcription and audiobook creation in one desktop app. According to the project, it supports 646 languages, including German. You download the models in the built-in Model Manager, which also shows you each model's license. The app works without an account. Pro and cloud features are optional and cost extra, but you don't need them for local use.

- **Level:** Beginner
- **Hardware:** CPU is enough (slower) · NVIDIA GPU or Apple Silicon (M-series chip) much faster
- **License:** AGPL-3.0 (app), models under their own licenses
- **Links:** [Website](https://voicestudio.sh) · [GitHub](https://github.com/debpalash/VoiceStudio)

## Install

### Linux

```bash
# Download and run the official install script
curl -fsSL https://voicestudio.sh/install | sh

# Alternative: download the .deb package from the release page and install it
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

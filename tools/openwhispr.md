# OpenWhispr

**Dictation app for every OS: press a shortcut, speak, and the text lands right in the active app.**

OpenWhispr turns your speech into text at the press of a shortcut and pastes it wherever your cursor is, whether that's email, chat or a word processor. With local models like Whisper or NVIDIA Parakeet, everything stays on your machine, with no account or API key needed. Cloud providers with your own key are just an extra option. On top of that, you get meeting recordings with speaker detection and an optional AI agent.

- **Level:** Beginner
- **Hardware:** CPU is enough · a GPU or Apple Silicon speeds up local transcription
- **License:** MIT
- **Links:** [Website](https://docs.openwhispr.com) · [GitHub](https://github.com/OpenWhispr/openwhispr)

## Install

### Linux

```bash
# Download the right file from https://github.com/OpenWhispr/openwhispr/releases/latest

# Debian, Ubuntu, Mint, Pop!_OS (.deb)
sudo apt install ./OpenWhispr-*-linux-x64.deb

# Fedora, RHEL, openSUSE (.rpm)
sudo dnf install ./OpenWhispr-*-linux-x64.rpm

# Or as an AppImage (any distribution, no installation)
chmod +x OpenWhispr-*.AppImage
./OpenWhispr-*.AppImage

# Optional on Wayland: grant access for the paste helper (then log out and back in)
sudo usermod -aG input $USER
```

### macOS

```bash
# Option 1: Download the .dmg for Apple Silicon or Intel from https://github.com/OpenWhispr/openwhispr/releases/latest,
# drag OpenWhispr into your Applications folder and launch it from there

# Option 2: via Homebrew (the cask is community-maintained)
brew install --cask openwhispr

# On first launch, the app asks for microphone and Accessibility access (for automatic pasting)
```

### Windows

```powershell
# Download the .exe installer from https://github.com/OpenWhispr/openwhispr/releases/latest
# Run the installer; it creates shortcuts on the desktop and in the Start menu
# Note: The SmartScreen warning may still appear for new versions despite the signature
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/openwhispr/

[Back to the list](../README.md)

# OpenWhispr

**A dictation app for every OS: hit a hotkey, speak, and your text lands right in the active app.**

OpenWhispr turns your speech into text at the press of a hotkey and automatically inserts it wherever your cursor is, whether that's an email, a chat or a word processor. With local models like Whisper or NVIDIA Parakeet, everything stays on your machine, with no account or API key required. Cloud providers with your own key are purely an extra option. You also get meeting recordings with speaker recognition and an optional AI agent.

- **Level:** Beginner
- **Hardware:** CPU is enough · a GPU or Apple Silicon speeds up local recognition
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

# Option 2: via Homebrew (the cask is maintained by the community)
brew install --cask openwhispr

# On first launch, the app asks for microphone and Accessibility access (needed for automatic pasting)
```

### Windows

```powershell
# Download the .exe installer from https://github.com/OpenWhispr/openwhispr/releases/latest
# Run the installer; it creates shortcuts on the desktop and in the Start menu
# Note: the SmartScreen warning may appear for new versions even though they are signed
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/openwhispr/

[Back to the list](../README.md)

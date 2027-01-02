# Orca

**Desktop app that lets multiple AI coding agents work in parallel – each in its own workspace.**

With Orca, you launch several coding agents at once, such as OpenCode, Continue, Claude Code or Codex, and keep an eye on them in a single interface. Each agent gets its own Git worktree so they don't get in each other's way. Orca itself is free (MIT). The agents, however, run through your own accounts – one way to do it for free is OpenCode with a local model. There's also a companion app for iOS and Android.

- **Level:** Some experience
- **Hardware:** CPU is enough (the agents or their models do the heavy lifting)
- **License:** MIT
- **Links:** [Website](https://orca.dev) · [GitHub](https://github.com/stablyai/orca)

## Install

### Linux

```bash
# Download the AppImage from the official release
wget https://github.com/stablyai/orca/releases/latest/download/orca-linux.AppImage
# Make it executable and launch it
chmod +x orca-linux.AppImage
./orca-linux.AppImage

# Alternative for Arch Linux (AUR)
yay -S stably-orca-bin
```

### macOS

```bash
# Install via Homebrew
brew install --cask stablyai/orca/orca
# Update later
brew upgrade --cask stablyai/orca/orca

# Or download the DMG: Apple Silicon
# https://github.com/stablyai/orca/releases/latest/download/orca-macos-arm64.dmg
# Intel Mac
# https://github.com/stablyai/orca/releases/latest/download/orca-macos-x64.dmg
```

### Windows

```powershell
# Download the installer and double-click to run it:
# https://github.com/stablyai/orca/releases/latest/download/orca-windows-setup.exe
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/orca-ide/

[Back to the list](../README.md)

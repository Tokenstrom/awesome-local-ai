# goose

**Free AI agent for desktop and terminal that writes, runs and tests code – with local models too.**

goose handles programming and everyday tasks on its own: it writes and edits files, runs commands and tests the result. In the desktop app, choose “Use a Local Model” on first launch, and the model runs directly on your computer with no API key or account. Alternatively, connect one of more than 85 providers; costs may apply there.

- **Level:** Beginner
- **Hardware:** Any PC will do with a cloud provider · local models: lots of RAM or a GPU, depending on model size
- **License:** Apache-2.0
- **Links:** [Website](https://goose-docs.ai) · [GitHub](https://github.com/aaif-goose/goose)

## Install

### Linux

```bash
# Install the terminal version
curl -fsSL https://github.com/aaif-goose/goose/releases/download/stable/download_cli.sh | bash

# Set up provider and model
goose configure

# Desktop app (offers “Use a Local Model”): download the .deb or .rpm from the installation page, then
# Debian/Ubuntu (adjust the filename):
# sudo dpkg -i (filename).deb
# Fedora/RHEL (adjust the filename):
# sudo dnf install (filename).rpm
```

### macOS

```bash
# Install the desktop app via Homebrew
brew install --cask block-goose

# Then open goose and choose “Use a Local Model”

# Optional: install and set up the terminal version
brew install block-goose-cli
goose configure
```

### Windows

```powershell
# Desktop app: download Goose-win32-x64-setup.exe from the installation page and run it,
# then choose “Use a Local Model”

# Optional: install the terminal version in PowerShell
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/aaif-goose/goose/main/download_cli.ps1" -OutFile "download_cli.ps1"
.\download_cli.ps1

# Set up provider and model
goose configure
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/goose/

[Back to the list](../README.md)

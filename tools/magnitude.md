# Magnitude

**Local AI app that spreads large language models across GPU, RAM and SSD, no pro hardware required**

Magnitude is a desktop app built on its own Rust engine. It offloads the weights of large models in tiers. The parts used most stay in VRAM (video memory), and the rest sits in RAM or on the SSD. On first launch it checks your machine, suggests models that fit, downloads them with one click and takes you straight to the chat. You can connect coding agents like OpenCode or Codex with one click, and other programs through an OpenAI-compatible API.

- **Level:** Beginner
- **Hardware:** CPU is enough · Apple Silicon, NVIDIA, AMD or Intel GPU is much faster · a fast NVMe SSD helps with large models
- **License:** Apache-2.0
- **Links:** [Website](https://magnitude.dev) · [GitHub](https://github.com/magnitudedev/magnitude)

## Install

### Linux

```bash
# Desktop app via install script (detects architecture and package format on its own, needs curl and openssl)
curl -fsSL https://magnitude.dev/install.sh | sh -s -- --desktop

# Alternatively: install a downloaded package (adjust the file name if needed)
# Ubuntu/Debian:
sudo apt update
sudo apt install ./magnitude-desktop.deb
# Fedora/Red Hat:
sudo dnf install ./magnitude-desktop.rpm
# Arch:
sudo pacman -U ./magnitude-desktop.pkg.tar.zst

# Then open Magnitude from your applications menu
```

### macOS

```bash
# Install the desktop app (Apple Silicon or Intel, macOS 15 Sequoia or later)
curl -fsSL https://magnitude.dev/install.sh | sh -s -- --desktop

# Then launch Magnitude from your Applications folder
```

### Windows

```powershell
# Install the desktop app in PowerShell
& ([scriptblock]::Create((irm https://magnitude.dev/install.ps1))) -Desktop

# Then open Magnitude from the Start menu
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/magnitude/

[Back to the list](../README.md)

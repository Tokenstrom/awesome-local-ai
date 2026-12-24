# Linger

**A personal AI agent with memory that runs locally and uses large models on ordinary hardware.**

Linger is a desktop agent that divides tasks among teams of agents, remembers things in a knowledge wiki and follows up on its own initiative. It can also control your desktop and browser. An included installation script picks a local model to match your hardware. According to the developers, this even lets a 125B model run on a 12 GB graphics card with 64 GB of RAM.

- **Level:** Some experience
- **Hardware:** Mac with Apple Silicon and 16 GB or more · Windows/Linux x64, NVIDIA with 8 GB VRAM or more + 32 GB RAM recommended
- **License:** Linger Open Source License (Apache 2.0 with additional terms)
- **Links:** [GitHub](https://github.com/simplexai-labs/linger)

## Install

### Linux

```bash
# 1. Download the desktop app (x64, glibc 2.35 or newer) from the release page and extract it:
#    https://github.com/simplexai-labs/linger/releases  -> Linger-<version>-linux-x64.tar.gz

# 2. Set up local models (on the computer that will run the models)
git clone https://github.com/simplexai-labs/linger.git
cd linger
./scripts/install/install.sh
```

### macOS

```bash
# 1. Download Linger-<version>-macos-arm64.dmg from the release page (Apple Silicon, macOS 14 or later):
#    https://github.com/simplexai-labs/linger/releases
# 2. Drag Linger to "Applications". The app isn't signed yet, so remove the quarantine flag:
xattr -dr com.apple.quarantine /Applications/Linger.app
# If the terminal says "Operation not permitted", enable it under
# System Settings › Privacy & Security › App Management and try again.

# 3. Set up local models
git clone https://github.com/simplexai-labs/linger.git
cd linger
./scripts/install/install.sh
```

### Windows

```powershell
# 1. Download Linger-<version>-windows-x64-setup.exe (or the portable .zip) from the release page and install it:
#    https://github.com/simplexai-labs/linger/releases

# 2. Set up local models (in a PowerShell window WITHOUT administrator rights)
git clone https://github.com/simplexai-labs/linger.git
cd linger
powershell -ExecutionPolicy Bypass -File .\scripts\install\install.ps1
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/linger/

[Back to the list](../README.md)

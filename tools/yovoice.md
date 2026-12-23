# Yovoice

**Offline voice studio: read text aloud, clone voices and even generate songs – no cloud, no per-character fees**

Yovoice is a desktop app that brings several local speech models, including IndexTTS, VoxCPM2, OmniVoice and Qwen3-TTS, together under one interface. Use it to generate expressive speech, clone voices from short recordings or simply describe a voice in words. With ACE-Step 1.5, you can also create entire songs from a style description and lyrics. The interface is available in multiple languages, including German. You download the models right inside the app, with no command line required.

- **Level:** Beginner
- **Hardware:** CPU is enough (Linux uses the CPU by default, Vulkan GPU optional) · Mac with Apple Silicon via Metal · NVIDIA GPU on Windows much faster · Song model approx. 10 GB
- **License:** Apache-2.0 (some models have their own license)
- **Links:** [Website](https://yovoice.leemysw.com) · [GitHub](https://github.com/leemysw/yovoice)

## Install

### Linux

```bash
# Debian/Ubuntu: download yovoice-<version>-linux-x64.deb from github.com/leemysw/yovoice/releases, then in your download folder:
sudo apt install ./yovoice-<version>-linux-x64.deb
# Then launch yovoice from the application menu

# Other distributions: install WebKitGTK 4.1, e.g. on Fedora:
sudo dnf install webkit2gtk4.1
# Then extract yovoice-<version>-linux-x64.tar.gz and run this in the extracted folder:
./install.sh
# Note: there's no auto-update on Linux yet – get new versions from Releases again
```

### macOS

```bash
# macOS 14+ with Apple Silicon: download yovoice-<version>-macos-arm64.dmg from github.com/leemysw/yovoice/releases
# Open the disk image and drag yovoice into the Applications folder
# Then launch yovoice from Applications
```

### Windows

```powershell
# Windows 10/11 (x64): download the right setup file from github.com/leemysw/yovoice/releases
# Without an NVIDIA graphics card: the file ending in -setup.exe
# With an NVIDIA graphics card: -cuda12.4-setup.exe (also for older drivers) or -cuda13.3-setup.exe (needs a newer driver, smaller)
# Run the installer, then open yovoice from the Start menu
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/yovoice/

[Back to the list](../README.md)

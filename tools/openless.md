# OpenLess

**Hold a key, speak, let go: your words land as clean text right at the cursor in any app.**

OpenLess turns your spoken thoughts into tidy text or ready-to-use AI prompts and types them wherever your cursor is. You can pick a local offline engine (e.g. Apple Speech, Windows Foundry, sherpa or MLX) or add your own cloud API keys. According to the project, it can run 100% offline if you want. There are ready-made installers for macOS, Windows and Linux, plus apps for Android and iOS.

- **Level:** Beginner
- **Hardware:** CPU is enough · macOS 14+, Windows 10/11 (64-bit), Linux x86_64
- **License:** AGPL-3.0 (from 2.0; 1.x under MIT)
- **Links:** [Website](https://openless.top) · [GitHub](https://github.com/Open-Less/openless)

## Install

### Linux

```bash
# Download the .deb package (Debian/Ubuntu) from the releases page:
# https://github.com/Open-Less/openless/releases/latest
# File: OpenLess-Linux-egui-2.0.4-152-x86_64.deb
# Install from your Downloads folder:
sudo apt install ./OpenLess-Linux-egui-2.0.4-152-x86_64.deb
# For Fedora and similar, use the .rpm file instead:
# OpenLess-Linux-egui-2.0.4-152-x86_64.rpm
```

### macOS

```bash
# Download the DMG from the releases page (macOS 14 or newer):
# https://github.com/Open-Less/openless/releases/latest
# Apple Silicon: OpenLess_2.0.4_aarch64.dmg · Intel: OpenLess_2.0.4_x64.dmg
# Open the DMG and drag OpenLess into the Applications folder.
# If macOS says the app is "damaged" (not notarized), run:
xattr -cr /Applications/OpenLess.app
```

### Windows

```powershell
# Download the installer from the releases page (Windows 10/11, 64-bit):
# https://github.com/Open-Less/openless/releases/latest
# Recommended: OpenLess_2.0.4_x64-setup.exe (alternative: OpenLess_2.0.4_x64_en-US.msi)
# Double-click to install. The installer isn't signed:
# If SmartScreen warns you, choose "More info" → "Run anyway".
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/openless/

[Back to the list](../README.md)

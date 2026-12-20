# Stability Matrix

**One app to install and manage ComfyUI, Forge, Fooocus and more – with a shared model library.**

Stability Matrix is a launch hub for image AI: with a single click you install front ends like ComfyUI, Stable Diffusion WebUI Forge, Fooocus or SD.Next and keep them up to date. All front ends share one model folder, and you download models from CivitAI or Hugging Face right inside the app. The portable app ships with Python, Git and other dependencies built in.

- **Level:** Beginner
- **Hardware:** Nvidia GPU with 6–8 GB+ VRAM recommended · Mac only with Apple Silicon · plenty of disk space for models
- **License:** AGPL-3.0 (source code); prebuilt binaries under a separate EULA
- **Links:** [Website](https://lykos.ai) · [GitHub](https://github.com/LykosAI/StabilityMatrix)

## Install

### Linux

```bash
# Download the official Linux package (ZIP containing an AppImage)
wget https://github.com/LykosAI/StabilityMatrix/releases/latest/download/StabilityMatrix-linux-x64.zip
# Extract, make executable and launch
unzip StabilityMatrix-linux-x64.zip
chmod +x StabilityMatrix.AppImage
./StabilityMatrix.AppImage
# Note: newer versions need the fuse3 package (install it via your package manager).
# Without FUSE, use this:
# ./StabilityMatrix.AppImage --appimage-extract-and-run
```

### macOS

```bash
# Only for Macs with Apple Silicon (M1 or later)
# 1. Download the DMG:
#    https://github.com/LykosAI/StabilityMatrix/releases/latest/download/StabilityMatrix-macos-arm64.dmg
# 2. Open the disk image and drag "Stability Matrix.app" into the Applications folder
# 3. Launch it from Applications – if Gatekeeper blocks it, right-click and choose "Open"
```

### Windows

```powershell
# 1. Download the ZIP:
#    https://github.com/LykosAI/StabilityMatrix/releases/latest/download/StabilityMatrix-win-x64.zip
# 2. Extract it to the folder where you want Stability Matrix to live
# 3. Run StabilityMatrix.exe (if SmartScreen appears: "More info" > "Run anyway")
# If you get an error about a missing c10.dll, install the Visual C++ Redistributable:
#    https://aka.ms/vc14/vc_redist.x64.exe
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/stability-matrix/

[Back to the list](../README.md)

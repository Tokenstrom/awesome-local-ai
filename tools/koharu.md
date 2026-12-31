# Koharu

**A manga translator for the desktop: detects text, removes it from the image and drops in the translation.**

Koharu reads Japanese, Chinese, Korean and English manga pages, uses AI to remove the original text from the image and places the translation in the speech bubbles. It runs with local models on your graphics card, or through online providers if you prefer. You can export the results as images, PDF, CBZ or layered PSD files. How well German works as a target language depends on the model and isn't covered in the documentation.

- **Level:** Some experience
- **Hardware:** GPU required: NVIDIA Turing or newer (driver R580+), AMD via ROCm, or Apple Silicon · Vulkan also works, but is slower
- **License:** MIT or Apache-2.0 (your choice)
- **Links:** [Website](https://koharu.rs) · [GitHub](https://github.com/koharu-rs/koharu)

## Install

### Linux

```bash
# 1. Download the package for your processor (x86-64 or ARM64):
#    https://github.com/koharu-rs/koharu/releases/latest
# 2. Install the .deb or .rpm with your package manager
# Other distributions: use the AppImage (GTK 4 must be installed)
# 3. On first launch, keep the app open until the models have downloaded
```

### macOS

```bash
# Apple Silicon only, macOS 26 or later
brew install --cask koharu
# On first launch, keep the app open until the models have downloaded
```

### Windows

```powershell
# Install via WinGet
winget install --id mayocream.koharu
# Alternative: -setup.exe or .msi from the releases page
# On first launch, keep the app open until the models have downloaded
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/koharu/

[Back to the list](../README.md)

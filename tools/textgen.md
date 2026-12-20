# TextGen (formerly text-generation-webui)

**A desktop app for local language models: unzip, double-click, chat – no installation, no cloud.**

TextGen from oobabooga is the successor to the well-known text-generation-webui and now runs as a standalone desktop app in its own window. You download a ready-made package for your system that already contains everything it needs, then chat offline with GGUF models. The app can also understand images and call tools, sends no telemetry and can optionally provide an OpenAI-compatible API for other programs.

- **Level:** Beginner
- **Hardware:** CPU is enough for small models · GPU (NVIDIA/AMD/Vulkan) or Apple Silicon much faster
- **License:** AGPL-3.0
- **Links:** [GitHub](https://github.com/oobabooga/textgen)

## Install

### Linux

```bash
# 1. Download the right package from https://github.com/oobabooga/textgen/releases,
#    e.g. textgen-portable-4.9-linux-cpu.tar.gz (no GPU), -vulkan, -rocm7.2 (AMD) or -cuda12.4 / -cuda13.1 (NVIDIA)
# 2. Extract the package
tar -xzf textgen-portable-4.9-linux-cpu.tar.gz
# 3. Switch to the extracted folder and launch the app (a window opens)
cd <extracted-folder>
./textgen
```

### macOS

```bash
# 1. Download the package from https://github.com/oobabooga/textgen/releases:
#    textgen-portable-4.9-macos-arm64.tar.gz (Apple Silicon) or -macos-x86_64.tar.gz (Intel)
# 2. Extract the package
tar -xzf textgen-portable-4.9-macos-arm64.tar.gz
# 3. Remove the macOS quarantine flag from the extracted folder (required per the official instructions)
xattr -cr /path/to/your/textgen-folder
# 4. Launch the app
cd /path/to/your/textgen-folder
./textgen
```

### Windows

```powershell
# 1. Download the right ZIP from https://github.com/oobabooga/textgen/releases,
#    e.g. textgen-portable-4.9-windows-cpu.zip, -vulkan, -rocm7.2 (AMD) or -cuda12.4 / -cuda13.1 (NVIDIA)
#    Tip: if nvidia-smi shows CUDA 13.1 or later, pick cuda13.1, otherwise cuda12.4
# 2. Extract the ZIP (right-click > Extract All)
# 3. In the extracted folder, double-click textgen.bat and a window opens
.\textgen.bat
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/textgen/

[Back to the list](../README.md)

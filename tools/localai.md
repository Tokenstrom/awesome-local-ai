# LocalAI

**Your own AI server for chat, images, speech and video – runs entirely on your machine, even without a GPU.**

LocalAI downloads open models for chat, image generation, speech recognition and text-to-speech and runs them locally. You control everything through a web interface in your browser (http://localhost:8080). Since version 5.0, there's a desktop app for macOS and Linux that installs, updates, starts and stops the server for you. Also new: projects, file management and team sharing.

- **Level:** Some experience
- **Hardware:** CPU is enough · a GPU (NVIDIA, AMD, Vulkan) makes it much faster
- **License:** MIT
- **Links:** [Website](https://localai.io) · [GitHub](https://github.com/mudler/LocalAI)

## Install

### Linux

```bash
# Install the program (the script verifies the download's checksum)
curl -sSL https://localai.io/install.sh | sh
# Start the server, then open http://localhost:8080 in your browser
local-ai

# Alternative: download the desktop app from https://github.com/mudler/LocalAI/releases/latest
# Alternative with Docker (CPU only):
docker run -ti --name local-ai -p 8080:8080 localai/localai:latest
```

### macOS

```bash
# Apple Silicon Macs only (M1 and newer). Easiest option: download the desktop app's DMG file from
# https://github.com/mudler/LocalAI/releases/latest and install it
# Or install from the terminal:
curl -sSL https://localai.io/install.sh | sh
# Start the server, then open http://localhost:8080 in your browser
local-ai
```

### Windows

```powershell
# Download, review and run the install script (PowerShell)
irm https://localai.io/install.ps1 -OutFile install.ps1
Get-Content .\install.ps1
powershell -ExecutionPolicy Bypass -File .\install.ps1
# Load a small sample model
.\local-ai.exe model install huggingface://bartowski/Llama-3.2-1B-Instruct-GGUF:Q4_K_M
# Start so it's only reachable from your own machine, then open http://localhost:8080
./local-ai.exe --address 127.0.0.1:8080 --api-key your-key-here
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/localai/

[Back to the list](../README.md)

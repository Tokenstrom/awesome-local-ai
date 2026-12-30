# InferSSD / WiCi Infer

**Streams the experts of giant MoE models from your SSD, so 800B models can run on ordinary PCs.**

InferSSD is built on llama.cpp. With mixture-of-experts models, it reads only the experts needed at that moment from the SSD, so you can run models that are larger than your RAM or VRAM. For macOS (Apple Silicon) and Windows there's the free WiCi Infer app: it sets everything up, downloads models and starts the chat, no terminal required. If you prefer the command line, you get a web interface and an OpenAI-compatible API at 127.0.0.1:8080. The API has no authentication, so think twice before exposing it on your network.

- **Level:** Some experience
- **Hardware:** Small models from about 8 GB RAM · Large MoE models need a fast NVMe SSD with 250–500 GB of free space and a GPU with 16 GB+ VRAM or a Mac with plenty of unified memory
- **License:** Apache-2.0
- **Links:** [GitHub](https://github.com/wici-ai/inferssd)

## Install

### Linux

```bash
# Install: builds from source for your CPU/GPU, takes about 2–12 minutes
# Required first: Git, Python 3.9+, a C/C++ compiler, systemd with cgroup v2, and the CUDA Toolkit or the ROCm HIP SDK
curl -fsSL https://github.com/wici-ai/inferssd/releases/latest/download/install.sh | sh

# Chat right in the terminal
inferssd cli -hf mrfakename/DeepSeek-V4.1-Flash-1017-GGUF

# Or start the web interface + API at http://127.0.0.1:8080
inferssd serve -hf mrfakename/DeepSeek-V4.1-Flash-1017-GGUF
```

### macOS

```bash
# Easiest option: download and launch the WiCi Infer app (Apple Silicon, macOS 15+)
# https://appapi.wici.ai/versioning/wici-infer/redirect/macos-latest

# Or install from the terminal (prebuilt package, no developer tools needed)
curl -fsSL https://github.com/wici-ai/inferssd/releases/latest/download/install.sh | sh

# Start the web interface + API at http://127.0.0.1:8080
inferssd serve -hf mrfakename/DeepSeek-V4.1-Flash-1017-GGUF
```

### Windows

```powershell
# Easiest option: download and launch the WiCi Infer app (Windows 10/11, x64)
# https://appapi.wici.ai/versioning/wici-infer/redirect/windows-latest

# Or install in PowerShell (prebuilt package)
irm https://github.com/wici-ai/inferssd/releases/latest/download/install.ps1 | iex

# Start the web interface + API at http://127.0.0.1:8080
inferssd serve -hf mrfakename/DeepSeek-V4.1-Flash-1017-GGUF
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/inferssd/

[Back to the list](../README.md)

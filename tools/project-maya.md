# Project Maya

**Runs huge open language models like GLM-5.3-Flash on a single gaming graphics card – with chat in your browser.**

Project Maya cleverly spreads very large AI models across your graphics card, RAM and SSD. That lets models with hundreds of billions of parameters, such as GLM-5.3-Flash, DeepSeek-V4.1-Flash or MiniMax-M3.1-Flash, run on just a single RTX card. The setup asks which model you want, downloads it and starts it. You then chat in the browser dashboard, where you also get a live view of your hardware, and you can connect other programs through an OpenAI- or Anthropic-compatible API.

- **Level:** Advanced
- **Hardware:** NVIDIA RTX 20 or newer (or some AMD cards with ROCm 7) · at least 32 GB RAM, ideally 88 GB+ of RAM and VRAM combined · fast NVMe SSD with 75–470 GB free
- **License:** MIT (models have their own licenses)
- **Links:** [GitHub](https://github.com/mw00/project-maya)

## Install

### Linux

```bash
# Prerequisites: NVIDIA driver, CUDA 12.x, g++ and Python 3.10+.
# If anything is missing, the setup shows you the right command.
# Download the project and start the setup (choose model, download, build, launch)
git clone https://github.com/mw00/project-maya.git && cd project-maya
./setup.sh
# Then open in your browser: http://127.0.0.1:8080

# Optional: improves PDF reading
sudo apt install poppler-utils
```

### Windows

```powershell
# Prerequisites: NVIDIA driver + CUDA Toolkit 12.8, Visual Studio 2022 Build Tools (C++ desktop),
# Git for Windows and 64-bit Python 3.10+, e.g.:
winget install -e --id Python.Python.3.12 --scope user

# Open a new PowerShell window and download the project
git clone https://github.com/mw00/project-maya.git
cd project-maya
# Check your PC
.\START-MAYA.bat --check
# Setup: specify the drive/folder for the models (adjust the path)
.\START-MAYA.bat --setup --models-dir "D:\Maya-models"
# Start Maya, then open http://127.0.0.1:8080 in your browser
.\START-MAYA.bat
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/project-maya/

[Back to the list](../README.md)

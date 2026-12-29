# DeepTutor

**Your personal AI tutor: explains material, creates quizzes and learns from your own documents.**

DeepTutor is an open-source learning environment powered by AI. It explains things in a chat, creates quizzes and learning paths, solves problems step by step and turns your PDFs and notes into a knowledge base that its answers draw on. You need a language model: either a local one via LM Studio, llama.cpp or Lemonade, or an API key. What sets it apart is a memory you can inspect, which the tutor uses to track your progress across sessions.

- **Level:** Some experience
- **Hardware:** CPU is enough for the app · for local models, a GPU with 8 GB VRAM or more or Apple Silicon is recommended
- **License:** Apache-2.0
- **Links:** [Website](https://github.com/HKUDS/DeepTutor) · [GitHub](https://github.com/HKUDS/DeepTutor)

## Install

### Linux

```bash
# There's no desktop app for Linux; the easiest way to run DeepTutor is with Docker:
docker run --rm --name deeptutor \
  -p 127.0.0.1:3782:3782 \
  -v deeptutor-data:/app/data \
  ghcr.io/hkuds/deeptutor:latest
# Then open in your browser: http://127.0.0.1:3782

# Alternatively via PyPI (requires Python 3.11–3.14 and Node.js 20.9+):
mkdir -p my-deeptutor && cd my-deeptutor
python -m pip install -U "deeptutor[full]"
deeptutor init      # Setup, e.g. which model you want to use
deeptutor start     # starts the web interface
```

### macOS

```bash
# Easiest option: download the desktop app (preview version)
# https://github.com/HKUDS/DeepTutor/releases/latest
# Open the DMG for Apple Silicon or Intel and drag “Open DeepTutor” into the Applications folder

# Alternatively via PyPI (requires Python 3.11–3.14 and Node.js 20.9+):
mkdir -p my-deeptutor && cd my-deeptutor
python -m pip install -U "deeptutor[full]"
deeptutor init      # Setup, e.g. which model you want to use
deeptutor start     # starts the web interface
```

### Windows

```powershell
# Easiest option: download the desktop app (preview version)
# https://github.com/HKUDS/DeepTutor/releases/latest
# Run the setup .exe, or unpack the portable ZIP and start “Open DeepTutor.exe”
# Note: the builds aren't signed, so SmartScreen may show a warning

# Alternatively via PyPI in PowerShell (requires Python 3.11–3.14 and Node.js 20.9+):
mkdir my-deeptutor; cd my-deeptutor
python -m pip install -U "deeptutor[full]"
deeptutor init      # Setup, e.g. which model you want to use
deeptutor start     # starts the web interface
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/deeptutor/

[Back to the list](../README.md)

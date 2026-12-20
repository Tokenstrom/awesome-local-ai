# LLM Wiki

**A desktop app that automatically builds a linked AI wiki from your PDFs, Office files and notes**

LLM Wiki ingests your documents (PDF, DOCX, PPTX, XLSX, EPUB, images, audio, web clips) and has a language model gradually build a persistent, interlinked wiki from them, instead of searching everything from scratch for every question. You can use a local model via Ollama so nothing leaves your premises; OpenAI, Anthropic, Google or custom endpoints work too. A standout feature is the built-in MCP server, which lets coding agents tap into your knowledge as well.

- **Level:** Beginner
- **Hardware:** CPU is enough for the app · local models via Ollama need 8 GB+ RAM, a GPU speeds things up · macOS on Apple Silicon only
- **License:** GPL-3.0
- **Links:** [GitHub](https://github.com/nashsu/llm_wiki)

## Install

### Linux

```bash
# Download the prebuilt .deb package for version 0.6.13 from the official releases (Debian/Ubuntu, x86_64)
wget https://github.com/nashsu/llm_wiki/releases/download/v0.6.13/LLM.Wiki_0.6.13_amd64.deb
# Install
sudo apt install ./LLM.Wiki_0.6.13_amd64.deb
# Alternative without installing: download and run the AppImage
wget https://github.com/nashsu/llm_wiki/releases/download/v0.6.13/LLM.Wiki_0.6.13_amd64.AppImage
chmod +x LLM.Wiki_0.6.13_amd64.AppImage
./LLM.Wiki_0.6.13_amd64.AppImage
# Then pick a provider in the settings, e.g. Ollama for local models
```

### macOS

```bash
# Download the Apple Silicon .dmg from the official releases
curl -LO https://github.com/nashsu/llm_wiki/releases/download/v0.6.13/LLM.Wiki_0.6.13_aarch64.dmg
# Open it and drag the app into the Applications folder
open LLM.Wiki_0.6.13_aarch64.dmg
# Then pick a provider in the settings, e.g. Ollama for local models
```

### Windows

```powershell
# Download the installer from the official releases
Invoke-WebRequest -Uri https://github.com/nashsu/llm_wiki/releases/download/v0.6.13/LLM.Wiki_0.6.13_x64-setup.exe -OutFile LLM.Wiki_0.6.13_x64-setup.exe
# Run the installer and click through it
.\LLM.Wiki_0.6.13_x64-setup.exe
# Then pick a provider in the settings, e.g. Ollama for local models
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/llm-wiki/

[Back to the list](../README.md)

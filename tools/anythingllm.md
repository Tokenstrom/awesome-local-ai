# AnythingLLM Desktop

**Desktop app for chatting with your own PDFs and documents – local, private and zero setup.**

AnythingLLM is an all-in-one app for local AI. Drag in PDFs, Word files or web pages and ask questions about them; the built-in document search (RAG) gives you answers along with their sources. A language model runs right inside the app, but you can also connect Ollama or LM Studio. Agents, tools via MCP and a meeting assistant are included too, and you don't need any coding skills.

- **Level:** Beginner
- **Hardware:** CPU is enough for small models · much faster with 16 GB+ RAM, a GPU or Apple Silicon
- **License:** MIT
- **Links:** [Website](https://anythingllm.com) · [GitHub](https://github.com/Mintplex-Labs/anything-llm)

## Install

### Linux

```bash
# Download the installer script
curl -fsSL https://cdn.anythingllm.com/latest/installer.sh -o installer.sh
# Make the script executable
chmod +x installer.sh
# Run the installer (not as root; on Ubuntu, answer yes when asked about the AppArmor rule)
./installer.sh
# Launch the app (installed in your home folder by default)
./AnythingLLMDesktop.AppImage
```

### macOS

```bash
# Install via Homebrew
brew install --cask anythingllm
# Or download the .dmg and drag it into your Applications folder:
# Apple Silicon: https://cdn.anythingllm.com/latest/AnythingLLMDesktop-Silicon.dmg
# Intel:         https://cdn.anythingllm.com/latest/AnythingLLMDesktop.dmg
```

### Windows

```powershell
# Download the installer (x64): https://cdn.anythingllm.com/latest/AnythingLLMDesktop.exe
# ARM64 version: https://cdn.anythingllm.com/latest/AnythingLLMDesktop-Arm64.exe
# Double-click to install (choose "Only for current user") or install silently from your Downloads folder:
.\AnythingLLMDesktop.exe /S
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/anythingllm/

[Back to the list](../README.md)

# Atomic Chat

**Desktop app for local language models with built-in model search, an image and audio studio, and one-click agent launch**

Atomic Chat lets you download open models such as Qwen, Gemma, Llama or Mistral straight from Hugging Face and chat privately on your own computer. It supports GGUF and MLX. The app comes with more than a dozen inference engines, including llama.cpp, MLX and vLLM. You also get an OpenAI-compatible API on localhost, MCP support and coding agents like OpenCode that you launch with a click. If you want, you can add cloud providers with your own key.

- **Level:** Beginner
- **Hardware:** CPU is enough for small models · 8 GB RAM for 3B, 16 GB for 7B, 32 GB for 13B · GPU (Vulkan/Metal) speeds things up
- **License:** Apache-2.0
- **Links:** [Website](https://github.com/AtomicBot-ai/Atomic-Chat) · [GitHub](https://github.com/AtomicBot-ai/Atomic-Chat)

## Install

### Linux

```bash
# Option A: download the AppImage from github.com/AtomicBot-ai/Atomic-Chat/releases, then:
chmod +x Atomic.Chat_*_amd64.AppImage
./Atomic.Chat_*_amd64.AppImage
# If you're asked for FUSE (Debian/Ubuntu):
sudo apt install fuse libfuse2

# Option B: set up the package repository for Debian/Ubuntu (updates then arrive via apt)
curl -fsSL https://atomic-chat-packages.fsn1.your-objectstorage.com/atomic-chat.gpg | sudo tee /usr/share/keyrings/atomic-chat-app.gpg >/dev/null
echo "deb [signed-by=/usr/share/keyrings/atomic-chat-app.gpg] https://atomic-chat-packages.fsn1.your-objectstorage.com/deb stable main" | sudo tee /etc/apt/sources.list.d/atomic-chat-app.list
sudo apt update && sudo apt install atomic-chat

# Fedora 40+:
sudo curl -fsSL -o /etc/yum.repos.d/atomic-chat-app.repo https://atomic-chat-packages.fsn1.your-objectstorage.com/rpm/atomic-chat.repo
sudo dnf install atomic-chat

# Arch Linux (AUR):
yay -S atomic-chat-bin
```

### macOS

```bash
# macOS 13.6 or later: download the latest Mac file (universal) from github.com/AtomicBot-ai/Atomic-Chat/releases
# Open the file, drag Atomic Chat into the “Applications” folder, then launch it
```

### Windows

```powershell
# Windows 10/11: download the installer (x64-setup.exe) from github.com/AtomicBot-ai/Atomic-Chat/releases
# Double-click the installer to run it, then open Atomic Chat from the Start menu
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/atomic-chat/

[Back to the list](../README.md)

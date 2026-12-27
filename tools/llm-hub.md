# LLM Hub

**One app for local AI chat, images, video and music – on phone and PC, completely offline**

LLM Hub packs many AI tools into one app: chat with local language models, image, video and music generation, plus text-to-speech, transcription and voice cloning on your phone. The new desktop version also makes your local models available to other programs through an OpenAI- and Anthropic-compatible API. You don't need an account or the cloud. Download models right in the app under Settings → Download Models.

- **Level:** Beginner
- **Hardware:** Recent smartphone or PC with 16 GB RAM · Mac only with Apple silicon and macOS 26
- **License:** PolyForm Noncommercial 1.0.0 (source available, free for personal use, commercial use only with permission)
- **Links:** [Website](https://github.com/timmyy123/LLM-Hub) · [GitHub](https://github.com/timmyy123/LLM-Hub)

## Install

### Linux

```bash
# Ubuntu 24.04+/Debian: download and install the .deb package
wget https://github.com/timmyy123/LLM-Hub/releases/download/desktop-v0.1.3/llmhub_0.1.3_amd64.deb
sudo apt install ./llmhub_0.1.3_amd64.deb

# Other distributions (GTK 4 and libadwaita 1.4+ required): AppImage
wget https://github.com/timmyy123/LLM-Hub/releases/download/desktop-v0.1.3/LLMHub-0.1.3-x86_64.AppImage
chmod +x LLMHub-0.1.3-x86_64.AppImage
./LLMHub-0.1.3-x86_64.AppImage
# In the app: Settings → Download Models → download a model, then start chatting
```

### macOS

```bash
# Apple silicon with macOS 26 or newer only
# Download the DMG, open it and drag "LLM Hub Desktop" into your Applications folder:
# https://github.com/timmyy123/LLM-Hub/releases/download/desktop-v0.1.3/LLMHub-0.1.3-macos-arm64.dmg
# iPhone/iPad: install the "LLM Hub" app from the App Store
```

### Windows

```powershell
# Download and run the installer (Intel/AMD PC, Windows 10 2004 or newer):
# https://github.com/timmyy123/LLM-Hub/releases/download/desktop-v0.1.3/LLMHub-0.1.3-win-x64-setup.exe
# Snapdragon PCs: LLMHub-0.1.3-win-arm64-setup.exe
# The installer isn't signed yet: when the warning appears, click "More info" → "Run anyway"
# Android: install the "LLM Hub" app from Google Play
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/llm-hub/

[Back to the list](../README.md)

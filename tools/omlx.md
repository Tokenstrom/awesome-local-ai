# oMLX

**Local AI server for Apple Silicon Macs with a menu bar app, built-in chat and model downloads**

oMLX runs language models fast on your M-series Mac, and you control it from the menu bar. Open localhost:8000/admin for a dashboard with a chat window and model management, where you can also download models straight from Hugging Face. oMLX splits the KV cache across RAM and SSD, so even long conversations stay snappy. It also has an OpenAI- and Anthropic-compatible API for other apps.

- **Level:** Beginner
- **Hardware:** Mac with Apple Silicon (M1–M5) and macOS 15 Sequoia or later only · 16 GB RAM or more recommended
- **License:** Apache-2.0
- **Links:** [GitHub](https://github.com/jundot/omlx)

## Install

### macOS

```bash
# Easiest way: download the .dmg from https://github.com/jundot/omlx/releases and drag the app into your Applications folder

# Alternatively via Homebrew (no full Xcode required):
brew tap jundot/omlx https://github.com/jundot/omlx
brew install jundot/omlx/omlx

# Start the server in the background
omlx start

# Then open the chat in your browser: http://localhost:8000/admin/chat

# Update later
brew update && brew upgrade omlx
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/omlx/

[Back to the list](../README.md)

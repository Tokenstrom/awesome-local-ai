# oMLX

**Local AI server for Apple Silicon Macs with a menu bar app, built-in chat and model downloads**

oMLX runs language models fast on your M-series Mac. You control it conveniently from the menu bar. At localhost:8000/admin you'll find a dashboard with a chat window and model management, and you can download models directly from Hugging Face. Because the KV cache is spread across RAM and SSD, even long conversations stay snappy. There's also an OpenAI- and Anthropic-compatible API for other apps.

- **Level:** Beginner
- **Hardware:** Apple Silicon Macs only (M1–M5) with macOS 15 Sequoia or later · 16 GB RAM or more recommended
- **License:** Apache-2.0
- **Links:** [GitHub](https://github.com/jundot/omlx)

## Install

### macOS

```bash
# Easiest way: download the .dmg from https://github.com/jundot/omlx/releases and drag the app to the Applications folder

# Alternatively, via Homebrew (without the full Xcode):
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

# Voicebox

**A local AI voice studio: clone voices, have text read aloud and dictate, all without the cloud**

Voicebox is a desktop app that clones voices from short samples and generates speech in 23 languages. You can pick from eight TTS engines, including Qwen3-TTS, Chatterbox Multilingual and Kokoro. It also does hotkey dictation with Whisper. What makes it stand out: you manage every model from one interface, and it runs on a wide range of GPUs (NVIDIA, AMD, Intel Arc, Apple Silicon), or on the CPU alone if you have to.

- **Level:** Some experience
- **Hardware:** CPU is enough (e.g. with Kokoro) · GPU or Apple Silicon is much faster
- **License:** MIT
- **Links:** [Website](https://voicebox.sh) · [GitHub](https://github.com/jamiepine/voicebox)

## Install

### Linux

```bash
# There's no ready-made Linux package yet, so you have to build the app yourself.
# Requirements: Git, Rust, Bun, just (cargo install just) and the Tauri system packages
git clone https://github.com/jamiepine/voicebox.git
cd voicebox
# Set up dependencies
just setup
# Build the app; the output ends up in tauri/src-tauri/target/release/bundle/
just build
```

### macOS

```bash
# Download the DMG and install it as usual:
# Apple Silicon (M1–M4): https://voicebox.sh/download/mac-arm
# Intel Mac: https://voicebox.sh/download/mac-intel
```

### Windows

```powershell
# Download the MSI installer and double-click to run it:
# https://voicebox.sh/download/windows
# All versions: https://github.com/jamiepine/voicebox/releases/latest
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/voicebox/

[Back to the list](../README.md)

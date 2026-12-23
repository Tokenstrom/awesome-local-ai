# Anarlog

**AI notepad for meetings: records, transcribes and summarizes – with no bot in the call.**

Anarlog records meetings directly on your computer, converts them to text and stores everything in a local database – no account needed. Live on-device transcription is available only on Macs with Apple Silicon. On Windows and Linux (both in beta), Whisper transcribes the recording afterward. For local summaries, you connect Ollama or LM Studio. Cloud features (Anarlog Pro) are optional.

- **Level:** Beginner
- **Hardware:** Mac with macOS 15 or later (live only with Apple Silicon) · Windows/Linux: x64 CPU with AVX2
- **License:** MIT (enterprise parts commercial)
- **Links:** [Website](https://anarlog.so) · [GitHub](https://github.com/fastrepl/anarlog)

## Install

### Linux

```bash
# Debian/Ubuntu (beta): set up the package repository key
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://anarlog.so/apt/anarlog-archive-keyring.asc \
  | sudo tee /etc/apt/keyrings/anarlog.asc > /dev/null
sudo chmod a+r /etc/apt/keyrings/anarlog.asc

# Add the package repository
sudo tee /etc/apt/sources.list.d/anarlog.sources > /dev/null <<'EOF'
Types: deb
URIs: https://anarlog.so/apt
Suites: stable
Components: main
Signed-By: /etc/apt/keyrings/anarlog.asc
EOF

# Install
sudo apt update && sudo apt install anarlog

# Other distributions: download the AppImage from https://anarlog.so/download, then:
# chmod +x ./anarlog-*.AppImage
# ./anarlog-*.AppImage
```

### macOS

```bash
# Requires macOS 15 or later and Homebrew
brew install --cask anarlog

# Alternative without Homebrew: download the DMG from https://anarlog.so/download
# and drag Anarlog into the "Applications" folder
```

### Windows

```powershell
# No command needed (beta, 64-bit Windows)
# 1. Download the installer (EXE): https://anarlog.so/download
#    or get it from the Microsoft Store: https://apps.microsoft.com/detail/XPDLN196NKSW10
# 2. Run the installer and follow the steps
# 3. Open Anarlog and allow access to the microphone and system audio
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/anarlog/

[Back to the list](../README.md)

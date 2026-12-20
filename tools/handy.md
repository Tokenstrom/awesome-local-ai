# Handy

**Dictate instead of typing – press a key, speak, and the text lands in any app.**

Handy is a small dictation app: hold down a keyboard shortcut, speak, let go – and the recognized text is inserted right where your cursor is, whether that's in your browser, Word or a chat. Speech recognition (Whisper or Parakeet) runs completely offline on your computer.
You set the shortcut in the settings on first launch. That's also where you download the recognition model (for German and other languages, e.g. Whisper Turbo or Parakeet V3).

- **Level:** Beginner
- **Hardware:** CPU is enough (Parakeet V3), faster with a GPU · models 0.5–1.6 GB
- **License:** MIT
- **Links:** [Website](https://handy.computer) · [GitHub](https://github.com/cjpais/Handy)

## Install

### Linux

```bash
# Ubuntu/Debian: install helper tools for inserting text (X11: xdotool, Wayland: wtype) and the latest version
sudo apt install -y libgtk-layer-shell0 xdotool wtype
wget -O handy.deb "$(curl -s https://api.github.com/repos/cjpais/Handy/releases/latest | grep -o 'https://[^"]*_amd64\.deb' | head -1)"
sudo apt install ./handy.deb
# Then launch "Handy" from your app menu. On Wayland, bind a keyboard shortcut in your system settings to
# the command "handy --toggle-transcription".
```

### macOS

```bash
brew install --cask handy
# or download the app from https://handy.computer; allow microphone and accessibility access on first launch
```

### Windows

```powershell
winget install cjpais.Handy
# Open Handy from the Start menu, download a model, set your keyboard shortcut
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/handy/

[Back to the list](../README.md)

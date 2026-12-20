# AutoClip

**Turns long podcasts, interviews and talks into ready-to-post short clips with subtitles, straight from a link.**

Paste a video link, pick your platform (TikTok, Reels, YouTube Shorts …) and you get up to ten ranked clips. Each one comes with subtitles, a thumbnail, a title, a description and hashtags. Cutting and rendering happen on your own machine. Whisper can generate the subtitles locally, and if you like, a local model via Ollama or LM Studio can handle the analysis instead of a cloud API key. There are ready-made installers for macOS (Apple Silicon) and Windows. On Linux, it runs via Docker.

- **Level:** Beginner
- **Hardware:** CPU is enough · a GPU speeds up transcription and local models
- **License:** MIT
- **Links:** [GitHub](https://github.com/zhouxiaoka/autoclip)

## Install

### Linux

```bash
# No desktop package for Linux – run it via Docker (requires Docker with Compose v2)
git clone https://github.com/zhouxiaoka/autoclip.git
cd autoclip
cp env.example .env
mkdir -p data logs uploads
docker compose up -d --build
# Then open in your browser: http://localhost:3000

# Only if you get permission errors on the folders:
docker compose run --rm --no-deps --user root --entrypoint sh autoclip -c 'chown -R autoclip:autoclip /app/data /app/logs /app/uploads'
docker compose up -d
```

### macOS

```bash
# Apple Silicon: download the .dmg from the latest release and install it
# https://github.com/zhouxiaoka/autoclip/releases/latest
# If Gatekeeper blocks it: System Settings → Privacy & Security → "Open Anyway"

# Intel Macs: run it via Docker
git clone https://github.com/zhouxiaoka/autoclip.git
cd autoclip
cp env.example .env
mkdir -p data logs uploads
docker compose up -d --build
# Then open in your browser: http://localhost:3000
```

### Windows

```powershell
# Windows 10/11 (x64): download the "-setup.exe" file from the latest release and run it
# https://github.com/zhouxiaoka/autoclip/releases/latest
# If SmartScreen appears: "More info" → "Run anyway"
# Python and FFmpeg are already bundled with the installer
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/autoclip/

[Back to the list](../README.md)

# HyperFrames

**HeyGen's open-source video toolkit: your AI agent builds clips in HTML, and you render them locally as MP4.**

HyperFrames turns HTML, CSS, images and animations into finished MP4 videos, like product intros, explainer clips or animated charts. It's easiest with a coding agent such as OpenCode or Claude Code. Describe the video in a sentence, the agent writes the code, and HyperFrames renders it on your machine without a watermark. You need Node.js 22.19 or newer and FFmpeg. You preview your video in the browser.

- **Level:** Advanced
- **Hardware:** A CPU is enough · requires Node.js 22.19+ and FFmpeg
- **License:** Apache-2.0
- **Links:** [Website](https://hyperframes.heygen.com) · [GitHub](https://github.com/heygen-com/hyperframes)

## Install

### Linux

```bash
# Prerequisite: Node.js 22.19+ and FFmpeg are installed
# Create a new video project
npx hyperframes init my-video
cd my-video
# Open a live preview in the browser
npx hyperframes preview
# Render the video as MP4
npx hyperframes render

# Optional: install skills for your AI agent (choose "Core Skills" in the menu)
npx skills add heygen-com/hyperframes
```

### macOS

```bash
# Prerequisite: Node.js 22.19+ and FFmpeg are installed
# Create a new video project
npx hyperframes init my-video
cd my-video
# Open a live preview in the browser
npx hyperframes preview
# Render the video as MP4
npx hyperframes render

# Optional: install skills for your AI agent (choose "Core Skills" in the menu)
npx skills add heygen-com/hyperframes
```

### Windows

```powershell
# Prerequisite: Node.js 22.19+ and FFmpeg are installed
# Create a new video project
npx hyperframes init my-video
cd my-video
# Open a live preview in the browser
npx hyperframes preview
# Render the video as MP4
npx hyperframes render

# Optional: install skills for your AI agent (choose "Core Skills" in the menu)
npx skills add heygen-com/hyperframes
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/hyperframes/

[Back to the list](../README.md)

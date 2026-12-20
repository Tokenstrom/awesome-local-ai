# Orkas

**A desktop app with a whole AI team: a lead agent hands out tasks to 16 specialist agents**

In Orkas, a Commander agent directs 16 built-in specialist agents that handle things like research, writing and automation. It can also bring in coding agents such as Claude Code or Codex. The packaged app includes 500 starter credits for Orkas's own model. You can also use your own API keys or connect local models from Ollama or LM Studio. Go to Settings → Models → Chat → Add model → Custom, then enter an OpenAI-compatible URL. If you build Orkas from source and use a local model, it runs completely offline.

- **Level:** Some experience
- **Hardware:** CPU is enough (cloud model or external local model) · local models need 16 GB RAM or a GPU, depending on size
- **License:** MIT
- **Links:** [Website](https://orkas.ai) · [GitHub](https://github.com/Orkas-AI/Orkas)

## Install

### Linux

```bash
# There's no Linux installer yet, so run it from source
# Requirements: Node.js 22.12+ (24 LTS recommended), glibc 2.34+, x64 or arm64
git clone https://github.com/Orkas-AI/Orkas.git
cd Orkas
./run.sh
# If native dependencies throw errors:
npm run native:repair
```

### macOS

```bash
# Recommended: download and install the packaged app (macOS 12+, Apple Silicon and Intel) from
# https://orkas.ai/download/
# Alternatively, build from source (requires Node.js 22.12+):
git clone https://github.com/Orkas-AI/Orkas.git
cd Orkas
./run.sh
```

### Windows

```powershell
# Recommended: download the installer (Windows 10+) from https://orkas.ai/download/
# Alternatively, build from source (requires Git and Node.js 22.12+):
git clone https://github.com/Orkas-AI/Orkas.git
cd Orkas
.\run.cmd
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/orkas/

[Back to the list](../README.md)

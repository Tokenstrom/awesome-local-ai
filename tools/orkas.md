# Orkas

**Desktop app with an entire AI team: a lead agent hands out tasks to 16 specialist agents**

In Orkas, a Commander agent directs 16 built-in specialist agents for things like research, writing or automation. If you like, it can also bring in coding agents such as Claude Code or Codex. The ready-made app comes with 500 starter credits for Orkas's own model. You can also use your own API keys or connect local models from Ollama or LM Studio: go to Settings → Models → Chat → Add model → Custom, then enter an OpenAI-compatible address. The version built from source can even run completely offline with a local model.

- **Level:** Some experience
- **Hardware:** CPU is enough (cloud model or external local model) · for local models, 16 GB RAM or a GPU depending on size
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
# If you get errors with native dependencies:
npm run native:repair
```

### macOS

```bash
# Recommended: download and install the ready-made app (macOS 12+, Apple Silicon and Intel) from
# https://orkas.ai/download/
# Or run it from source (requires Node.js 22.12+):
git clone https://github.com/Orkas-AI/Orkas.git
cd Orkas
./run.sh
```

### Windows

```powershell
# Recommended: download the ready-made installer (Windows 10+) from https://orkas.ai/download/
# Or run it from source (requires Git and Node.js 22.12+):
git clone https://github.com/Orkas-AI/Orkas.git
cd Orkas
.\run.cmd
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/orkas/

[Back to the list](../README.md)

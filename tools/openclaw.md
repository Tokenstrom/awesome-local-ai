# OpenClaw

**A personal AI agent on your own computer that you control from a chat app and that gets tasks done for you**

OpenClaw runs as a service on your own computer. You talk to it through chat apps or the web interface, and it gets things done: editing files, running commands, doing research and remembering things. It works with cloud models using your own API key, or with local models, for example via Ollama. The installer sets up Node.js and then launches straight into guided onboarding. Important: the agent can reach deep into your system. Only give it the permissions it really needs, and don't install third-party skills without checking them first.

- **Level:** Some experience
- **Hardware:** CPU is enough with a cloud model (your own API key) · GPU recommended for local models via Ollama
- **License:** MIT
- **Links:** [Website](https://openclaw.ai) · [GitHub](https://github.com/openclaw/openclaw)

## Install

### Linux

```bash
# Official install script: sets up Node.js, installs OpenClaw and starts onboarding
curl -fsSL https://openclaw.ai/install.sh | bash

# Check the installation
openclaw --version
openclaw doctor
```

### macOS

```bash
# Official install script: sets up Node.js, installs OpenClaw and starts onboarding
# (alternative: .dmg from the GitHub releases)
curl -fsSL https://openclaw.ai/install.sh | bash

# Check the installation
openclaw --version
openclaw doctor
```

### Windows

```powershell
# Official PowerShell installer (alternative: Windows Hub installer from the GitHub releases)
iwr -useb https://openclaw.ai/install.ps1 | iex

# Check the installation
openclaw --version
openclaw doctor
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/openclaw/

[Back to the list](../README.md)

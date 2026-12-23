# OpenCode

**The most popular open coding agent: plans, writes and tests code right inside your project.**

OpenCode works in your terminal like a colleague: it reads your project, runs commands, edits files and explains what it's doing. Pair it with a local model via Ollama and it costs nothing, and your code stays on your machine – but you can plug in cloud models too.
To run it locally, you need Ollama installed. If tool calls don't work, raise the context length in Ollama to 32k (Ollama app → Settings → Context length).

- **Level:** Some experience
- **Hardware:** qwen3-coder:30b needs about 20 GB of (V)RAM · cloud models run on any computer
- **License:** MIT
- **Links:** [Website](https://opencode.ai) · [GitHub](https://github.com/anomalyco/opencode)

## Install

### Linux

```bash
curl -fsSL https://opencode.ai/install | bash
export PATH="$HOME/.opencode/bin:$PATH"    # applied automatically in every new terminal from now on
ollama pull qwen3-coder:30b
# Add Ollama as a provider (overwrites any existing global OpenCode config):
mkdir -p ~/.config/opencode && cat > ~/.config/opencode/opencode.json <<'EOF'
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama (local)",
      "options": { "baseURL": "http://localhost:11434/v1" },
      "models": { "qwen3-coder:30b": { "name": "Qwen3 Coder 30B" } }
    }
  }
}
EOF
cd your-project && opencode
# In OpenCode, type "/models" and pick "Qwen3 Coder 30B", then just start typing
```

### macOS

```bash
curl -fsSL https://opencode.ai/install | bash
export PATH="$HOME/.opencode/bin:$PATH"    # applied automatically in every new terminal from now on
ollama pull qwen3-coder:30b
# Add Ollama as a provider (overwrites any existing global OpenCode config):
mkdir -p ~/.config/opencode && cat > ~/.config/opencode/opencode.json <<'EOF'
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama (local)",
      "options": { "baseURL": "http://localhost:11434/v1" },
      "models": { "qwen3-coder:30b": { "name": "Qwen3 Coder 30B" } }
    }
  }
}
EOF
cd your-project && opencode
# In OpenCode, type "/models" and pick "Qwen3 Coder 30B", then just start typing
```

### Windows

```powershell
# Most reliable in WSL (Ubuntu) using the Linux instructions. Directly on Windows (requires Node.js):
npm install -g opencode-ai
ollama pull qwen3-coder:30b
# Create the same config as on Linux at %USERPROFILE%\.config\opencode\opencode.json, then:
cd your-project; opencode
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/opencode/

[Back to the list](../README.md)

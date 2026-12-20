# Continue

**AI autocomplete and chat right inside VS Code – with local models.**

Continue is an extension for VS Code and JetBrains. It completes code as you type and answers questions about your project.
In Continue's settings, you pick Ollama as the provider and, for example, qwen2.5-coder as the model.

- **Level:** Beginner
- **Hardware:** Autocomplete: qwen2.5-coder:1.5b runs almost anywhere
- **License:** Apache-2.0
- **Links:** [Website](https://www.continue.dev) · [GitHub](https://github.com/continuedev/continue)

## Install

### Linux

```bash
code --install-extension Continue.continue
ollama pull qwen2.5-coder:1.5b
ollama pull qwen2.5-coder:7b
```

### macOS

```bash
code --install-extension Continue.continue
ollama pull qwen2.5-coder:1.5b
ollama pull qwen2.5-coder:7b
```

### Windows

```powershell
code --install-extension Continue.continue
ollama pull qwen2.5-coder:1.5b
ollama pull qwen2.5-coder:7b
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/continue/

[Back to the list](../README.md)

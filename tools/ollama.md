# Ollama

**The easiest way to run AI models like Gemma, Qwen or Llama locally.**

Ollama downloads and launches language models with a single command. Everything runs on your machine, and nothing goes out to the internet.
Almost every new open-source model shows up here within a few days.

- **Level:** Beginner
- **Hardware:** Runs on CPU, but a GPU is better. 8 GB VRAM: gemma4:e4b · 16–24 GB: qwen3.5:27b
- **License:** MIT
- **Links:** [Website](https://ollama.com) · [GitHub](https://github.com/ollama/ollama)

[Try it in Google Colab (free GPU)](https://colab.research.google.com/github/tokenstrom/awesome-local-ai/blob/main/colab/ollama.ipynb)

## Install

### Linux

```bash
curl -fsSL https://ollama.com/install.sh | sh    # asks for your sudo password
ollama run gemma4:e4b
# Exit the chat with /bye
```

### macOS

```bash
# Install the app from https://ollama.com/download and launch it, then in the terminal:
ollama run gemma4:e4b
```

### Windows

```powershell
winget install Ollama.Ollama
# open a new terminal, then:
ollama run gemma4:e4b
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/ollama/

[Back to the list](../README.md)

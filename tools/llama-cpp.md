# llama.cpp

**The engine behind Ollama and LM Studio – ready to use directly, with a built-in chat interface in your browser.**

llama.cpp runs language models in GGUF format on your own computer, on CPUs as well as Nvidia, AMD and Apple graphics. A single command downloads a model from Hugging Face and starts a server with its own web chat interface and an OpenAI-compatible API. You often get new models and features sooner than in programs built on top of it, and you have more control over the settings.

- **Level:** Some experience
- **Hardware:** CPU is enough for small models · GPU or Apple Silicon with plenty of memory for large ones
- **License:** MIT
- **Links:** [Website](https://llama.app) · [GitHub](https://github.com/ggml-org/llama.cpp)

## Install

### Linux

```bash
# Install llama.cpp with the official install script
curl -LsSf https://llama.app/install.sh | sh
# or via Homebrew
brew install llama.cpp

# Download a small test model and chat right in the terminal
llama cli -hf ggml-org/Qwen3.5-0.8B-GGUF

# Or start a server with a web chat interface (the address is shown in the terminal, usually http://localhost:8080)
llama serve -hf ggml-org/Qwen3.5-0.8B-GGUF
```

### macOS

```bash
# Install llama.cpp with the official install script
curl -LsSf https://llama.app/install.sh | sh
# or via Homebrew
brew install llama.cpp

# Download a small test model and chat right in the terminal
llama cli -hf ggml-org/Qwen3.5-0.8B-GGUF

# Or start a server with a web chat interface (the address is shown in the terminal, usually http://localhost:8080)
llama serve -hf ggml-org/Qwen3.5-0.8B-GGUF
```

### Windows

```powershell
# Install llama.cpp in PowerShell with the official script
irm https://llama.app/install.ps1 | iex
# or via Winget
winget install llama.cpp

# Download a small test model and chat right in the terminal
llama cli -hf ggml-org/Qwen3.5-0.8B-GGUF

# Or start a server with a web chat interface (the address is shown in the terminal, usually http://localhost:8080)
llama serve -hf ggml-org/Qwen3.5-0.8B-GGUF
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/llama-cpp/

[Back to the list](../README.md)

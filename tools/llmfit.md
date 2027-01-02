# llmfit

**Shows you which language models will really run smoothly on your computer – before you download them.**

llmfit detects your processor, RAM, graphics card and VRAM, then rates language models by how well they fit, how fast they run and how good they are. All you need is a terminal; you navigate the list with your keyboard, and “llmfit serve” gives you a web interface too. It works with Ollama, llama.cpp, MLX, Docker Model Runner and LM Studio – that's where you do the chatting, because llmfit isn't a chat program itself.

- **Level:** Beginner
- **Hardware:** CPU is enough · detects NVIDIA, AMD and Intel GPUs as well as Apple Silicon
- **License:** MIT
- **Links:** [GitHub](https://github.com/AlexsJones/llmfit)

## Install

### Linux

```bash
# Install llmfit (without sudo, to ~/.local/bin)
curl -fsSL https://llmfit.axjns.dev/install.sh | sh -s -- --local

# Start: shows your hardware and a ranked list of all models
# (/ = filter, h = help)
llmfit

# Or just print the recommendations
llmfit recommend
```

### macOS

```bash
# Install llmfit with Homebrew
brew install AlexsJones/llmfit/llmfit

# Start: shows your hardware and a ranked list of all models
# (/ = filter, h = help)
llmfit

# Or just print the recommendations
llmfit recommend
```

### Windows

```powershell
# Install llmfit with WinGet
winget install --exact --id AlexsJones.llmfit

# Start (preferably in a new terminal window)
# (/ = filter, h = help)
llmfit

# Or just print the recommendations
llmfit recommend
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/llmfit/

[Back to the list](../README.md)

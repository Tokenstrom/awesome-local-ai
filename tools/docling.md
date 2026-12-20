# Docling

**Turn PDFs, Word files and PowerPoint decks into clean Markdown, tables included.**

Docling extracts layout, tables and formulas from your documents. It's ideal for preparing your own files for an AI chat or for RAG.

- **Level:** Beginner
- **Hardware:** CPU is enough
- **License:** MIT
- **Links:** [GitHub](https://github.com/docling-project/docling)

[Try it in Google Colab (free GPU)](https://colab.research.google.com/github/tokenstrom/awesome-local-ai/blob/main/colab/docling.ipynb)

## Install

### Linux

```bash
# One-time setup: install uv (a Python package manager, no sudo needed)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uvx --python 3.12 docling --device cpu dokument.pdf
# Result: dokument.md in the current folder (first run downloads about 1 GB, roughly 15 seconds per page)
# Faster with a modern NVIDIA card: use --device cuda instead of --device cpu
```

### macOS

```bash
# One-time setup: install uv (a Python package manager, no sudo needed)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uvx --python 3.12 docling --device cpu dokument.pdf
# Result: dokument.md in the current folder (first run downloads about 1 GB, roughly 15 seconds per page)
# Faster with a modern NVIDIA card: use --device cuda instead of --device cpu
```

### Windows

```powershell
# One-time setup: install uv (a Python package manager)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
$env:Path = "$HOME\.local\bin;$env:Path"
uvx --python 3.12 docling --device cpu dokument.pdf
# Result: dokument.md in the current folder (first run downloads about 1 GB, roughly 15 seconds per page)
# Faster with a modern NVIDIA card: use --device cuda instead of --device cpu
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/docling/

[Back to the list](../README.md)

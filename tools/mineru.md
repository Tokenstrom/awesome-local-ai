# MinerU

**Turns complex PDFs with tables, formulas and columns into clean Markdown, locally and with a web interface.**

MinerU extracts content from PDFs and Office files and turns it into well-structured Markdown you can feed straight to a language model. Tables, formulas, footnotes and multi-column layouts stay intact. Run `mineru-kit webui` to open a web interface in your browser that shows the PDF and the result side by side. The basic tier runs on an ordinary CPU, and all you need is Python 3.11 to 3.14.

- **Level:** Some experience
- **Hardware:** CPU is enough (from 2 GB RAM, basic tier) · 8 GB RAM for the standard tier, faster with GPU/Apple Silicon
- **License:** MinerU Open Source License (Apache 2.0 with additional terms)
- **Links:** [GitHub](https://github.com/opendatalab/MinerU)

## Install

### Linux

```bash
# Install uv and create a Python 3.12 environment
pip install uv
uv venv .mineru --python 3.12
# Activate the environment
source .mineru/bin/activate
# Install MinerU
uv pip install -U "mineru>=4.0,<5"
# Convert a PDF straight to Markdown
mineru-kit parse document.pdf -o document.md --tier standard
# Or launch the web interface in your browser
mineru-kit webui
```

### macOS

```bash
# Install uv and create a Python 3.12 environment
pip install uv
uv venv .mineru --python 3.12
# Activate the environment
source .mineru/bin/activate
# Install MinerU
uv pip install -U "mineru>=4.0,<5"
# Convert a PDF straight to Markdown
mineru-kit parse document.pdf -o document.md --tier standard
# Or launch the web interface in your browser
mineru-kit webui
```

### Windows

```powershell
# Install uv and create a Python 3.12 environment
pip install uv
uv venv .mineru --python 3.12
# Activate the environment (PowerShell)
.\.mineru\Scripts\Activate.ps1
# Install MinerU
uv pip install -U "mineru>=4.0,<5"
# Convert a PDF straight to Markdown
mineru-kit parse document.pdf -o document.md --tier standard
# Or launch the web interface in your browser
mineru-kit webui
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/mineru/

[Back to the list](../README.md)

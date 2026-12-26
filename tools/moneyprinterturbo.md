# MoneyPrinterTurbo

**Enter a topic and get a finished short video with script, voice, subtitles and music.**

Type in a topic or keyword, and MoneyPrinterTurbo handles the rest in your browser: it has an AI write the script, finds matching stock footage on Pexels or Pixabay, voices the text with Edge TTS (no API key needed) and combines everything with subtitles and background music into portrait or landscape clips. You need a language model for the script: either an API key from a cloud provider or a fully local setup via Ollama. For the stock footage, get a free Pexels or Pixabay key and enter it in the interface's basic settings.

- **Level:** Some experience
- **Hardware:** CPU is enough (at least 4 cores, 4 GB RAM) · no GPU needed
- **License:** MIT
- **Links:** [GitHub](https://github.com/harry0703/MoneyPrinterTurbo)

## Install

### Linux

```bash
# Install uv (official installer from Astral)
curl -LsSf https://astral.sh/uv/install.sh | sh
# Download the project
git clone https://github.com/harry0703/MoneyPrinterTurbo.git
cd MoneyPrinterTurbo
# Install Python 3.11 and dependencies
uv python install 3.11
uv sync --frozen
# Start the web interface, then open http://127.0.0.1:8501
sh webui.sh
```

### macOS

```bash
# Install uv (official installer from Astral)
curl -LsSf https://astral.sh/uv/install.sh | sh
# Download the project
git clone https://github.com/harry0703/MoneyPrinterTurbo.git
cd MoneyPrinterTurbo
# Install Python 3.11 and dependencies
uv python install 3.11
uv sync --frozen
# Start the web interface, then open http://127.0.0.1:8501
sh webui.sh
```

### Windows

```powershell
# Easiest option: download the .7z package under "Assets" from the latest release (not the source code ZIP)
# https://github.com/harry0703/MoneyPrinterTurbo/releases
# Extract it to a path without spaces, special characters or Chinese characters
# Run update.bat once, then launch start.bat

# Or install manually with uv (PowerShell):
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
git clone https://github.com/harry0703/MoneyPrinterTurbo.git
cd MoneyPrinterTurbo
uv python install 3.11
uv sync --frozen
# Start the web interface, then open http://127.0.0.1:8501
.\webui.bat
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/moneyprinterturbo/

[Back to the list](../README.md)

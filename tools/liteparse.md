# LiteParse

**Turns PDFs, scans and Office files into clean, AI-ready text or Markdown – fast and fully local**

LiteParse from LlamaIndex is a command-line tool that converts PDFs, scans and – with LibreOffice – Word, Excel and PowerPoint files into text, Markdown or JSON. It can handle entire folders in one go. If you like, you can add the tiny OCR model OCRia-nano, which recognizes tables and page layout on a regular CPU better than the default Tesseract.

- **Level:** Some experience
- **Hardware:** CPU is enough, no GPU needed · OCRia-nano models around 60–75 MB
- **License:** Apache 2.0 (software) · OCRia-nano models: modified Open RAIL-M (free for personal use and small businesses)
- **Links:** [GitHub](https://github.com/run-llama/liteparse) · [Hugging Face](https://huggingface.co/llamaindex/OCRia-nano-1)

## Install

### Linux

```bash
# Install LiteParse (requires Python)
pip install liteparse
# Optional: LibreOffice for DOCX/XLSX/PPTX (Ubuntu/Debian)
sudo apt-get install libreoffice
# Optional: download the small OCR model OCRia-nano (one-time)
lit models pull ocria-nano
# Convert a PDF to Markdown
lit parse document.pdf --format markdown -o output.md
# Convert an entire folder
lit batch-parse ./input-directory ./output-directory
```

### macOS

```bash
# Install LiteParse (requires Python)
pip install liteparse
# Optional: LibreOffice for DOCX/XLSX/PPTX
brew install --cask libreoffice
# Optional: download the small OCR model OCRia-nano (one-time)
lit models pull ocria-nano
# Convert a PDF to Markdown
lit parse document.pdf --format markdown -o output.md
```

### Windows

```powershell
# Install LiteParse (requires Python)
pip install liteparse
# Optional: LibreOffice for DOCX/XLSX/PPTX (you may need to add C:\Program Files\LibreOffice\program to your PATH)
choco install libreoffice-fresh
# Optional: download the small OCR model OCRia-nano (one-time)
lit models pull ocria-nano
# Convert a PDF to Markdown
lit parse document.pdf --format markdown -o output.md
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/liteparse/

[Back to the list](../README.md)

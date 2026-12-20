# LiteParse

**Wandelt PDFs, Scans und Office-Dateien schnell und lokal in sauberen Text oder Markdown für KI um**

LiteParse von LlamaIndex ist ein Kommandozeilen-Werkzeug, das PDFs, Scans und mit LibreOffice auch Word-, Excel- und PowerPoint-Dateien in Text, Markdown oder JSON umwandelt. Auch ganze Ordner gehen auf einmal. Auf Wunsch lädst du das winzige OCR-Modell OCRia-nano nach. Es erkennt Tabellen und den Seitenaufbau auf einer normalen CPU besser als das Standard-Tesseract.

- **Niveau:** Etwas Erfahrung
- **Hardware:** CPU reicht, keine Grafikkarte nötig · OCRia-nano-Modelle etwa 60–75 MB
- **Lizenz:** Apache 2.0 (Programm) · OCRia-nano-Modelle: modifizierte Open RAIL-M (privat und für kleine Firmen frei)
- **Links:** [GitHub](https://github.com/run-llama/liteparse) · [Hugging Face](https://huggingface.co/llamaindex/OCRia-nano-1)

## Installation

### Linux

```bash
# LiteParse installieren (Python nötig)
pip install liteparse
# Optional: LibreOffice für DOCX/XLSX/PPTX (Ubuntu/Debian)
sudo apt-get install libreoffice
# Optional: kleines OCR-Modell OCRia-nano einmalig herunterladen
lit models pull ocria-nano
# PDF in Markdown umwandeln
lit parse document.pdf --format markdown -o output.md
# Ganzen Ordner umwandeln
lit batch-parse ./input-directory ./output-directory
```

### macOS

```bash
# LiteParse installieren (Python nötig)
pip install liteparse
# Optional: LibreOffice für DOCX/XLSX/PPTX
brew install --cask libreoffice
# Optional: kleines OCR-Modell OCRia-nano einmalig herunterladen
lit models pull ocria-nano
# PDF in Markdown umwandeln
lit parse document.pdf --format markdown -o output.md
```

### Windows

```powershell
# LiteParse installieren (Python nötig)
pip install liteparse
# Optional: LibreOffice für DOCX/XLSX/PPTX (ggf. C:\Program Files\LibreOffice\program zum PATH hinzufügen)
choco install libreoffice-fresh
# Optional: kleines OCR-Modell OCRia-nano einmalig herunterladen
lit models pull ocria-nano
# PDF in Markdown umwandeln
lit parse document.pdf --format markdown -o output.md
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/liteparse/

[Zurück zur Liste](../README.de.md)

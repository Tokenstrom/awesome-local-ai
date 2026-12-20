# Docling

**PDFs, Word und PowerPoint in sauberes Markdown umwandeln – inklusive Tabellen.**

Docling liest Dokumente mit Layout, Tabellen und Formeln aus. Perfekt, um eigene Unterlagen für einen KI-Chat oder für RAG vorzubereiten.

- **Niveau:** Einsteiger
- **Hardware:** CPU reicht
- **Lizenz:** MIT
- **Links:** [GitHub](https://github.com/docling-project/docling)

[In Google Colab ausprobieren (kostenlose GPU)](https://colab.research.google.com/github/tokenstrom/awesome-local-ai/blob/main/colab/docling.ipynb)

## Installation

### Linux

```bash
# Einmalig: uv installieren (Paketmanager für Python, braucht kein sudo)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uvx --python 3.12 docling --device cpu dokument.pdf
# Ergebnis: dokument.md im aktuellen Ordner (erster Start lädt ca. 1 GB, ca. 15 Sekunden pro Seite)
# Mit moderner NVIDIA-Karte schneller: --device cuda statt --device cpu
```

### macOS

```bash
# Einmalig: uv installieren (Paketmanager für Python, braucht kein sudo)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uvx --python 3.12 docling --device cpu dokument.pdf
# Ergebnis: dokument.md im aktuellen Ordner (erster Start lädt ca. 1 GB, ca. 15 Sekunden pro Seite)
# Mit moderner NVIDIA-Karte schneller: --device cuda statt --device cpu
```

### Windows

```powershell
# Einmalig: uv installieren (Paketmanager für Python)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
$env:Path = "$HOME\.local\bin;$env:Path"
uvx --python 3.12 docling --device cpu dokument.pdf
# Ergebnis: dokument.md im aktuellen Ordner (erster Start lädt ca. 1 GB, ca. 15 Sekunden pro Seite)
# Mit moderner NVIDIA-Karte schneller: --device cuda statt --device cpu
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/docling/

[Zurück zur Liste](../README.de.md)

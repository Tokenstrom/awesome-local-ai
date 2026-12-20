# rembg

**Hintergrund von Fotos automatisch entfernen.**

rembg stellt Personen, Produkte und Tiere frei und speichert ein PNG mit transparentem Hintergrund. Läuft auch ohne Grafikkarte.

- **Niveau:** Einsteiger
- **Hardware:** CPU reicht
- **Lizenz:** MIT
- **Links:** [GitHub](https://github.com/danielgatis/rembg)

[In Google Colab ausprobieren (kostenlose GPU)](https://colab.research.google.com/github/tokenstrom/awesome-local-ai/blob/main/colab/rembg.ipynb)

## Installation

### Linux

```bash
# Einmalig: uv installieren (Paketmanager für Python, braucht kein sudo)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uvx --python 3.12 --from "rembg[cpu,cli]" rembg i -m birefnet-general foto.jpg foto_freigestellt.png
# Ergebnis: foto_freigestellt.png mit transparentem Hintergrund (erster Start lädt ca. 1 GB Modell)
```

### macOS

```bash
# Einmalig: uv installieren (Paketmanager für Python, braucht kein sudo)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uvx --python 3.12 --from "rembg[cpu,cli]" rembg i -m birefnet-general foto.jpg foto_freigestellt.png
# Ergebnis: foto_freigestellt.png mit transparentem Hintergrund (erster Start lädt ca. 1 GB Modell)
```

### Windows

```powershell
# Einmalig: uv installieren (Paketmanager für Python)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
$env:Path = "$HOME\.local\bin;$env:Path"
uvx --python 3.12 --from "rembg[cpu,cli]" rembg i -m birefnet-general foto.jpg foto_freigestellt.png
# Ergebnis: foto_freigestellt.png mit transparentem Hintergrund (erster Start lädt ca. 1 GB Modell)
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/rembg/

[Zurück zur Liste](../README.de.md)

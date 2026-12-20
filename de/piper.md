# Piper

**Schnelle, natürliche Vorlesestimmen – auch auf Deutsch, ohne Grafikkarte.**

Piper wandelt Text in Sprache um und läuft sogar auf einem Raspberry Pi. Es gibt viele deutsche Stimmen, zum Beispiel "thorsten".

- **Niveau:** Einsteiger
- **Hardware:** CPU reicht
- **Lizenz:** GPL-3.0
- **Links:** [GitHub](https://github.com/OHF-Voice/piper1-gpl) · [Hugging Face](https://huggingface.co/rhasspy/piper-voices)

[In Google Colab ausprobieren (kostenlose GPU)](https://colab.research.google.com/github/tokenstrom/awesome-local-ai/blob/main/colab/piper.ipynb)

## Installation

### Linux

```bash
# Einmalig: uv installieren (Paketmanager für Python, braucht kein sudo)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uv venv --python 3.12 piper-env && source piper-env/bin/activate
uv pip install piper-tts
python -m piper.download_voices de_DE-thorsten-high
python -m piper -m de_DE-thorsten-high -f hallo.wav -- 'Hallo, das ist eine Testansage.'
# Ergebnis: hallo.wav im aktuellen Ordner
```

### macOS

```bash
# Einmalig: uv installieren (Paketmanager für Python, braucht kein sudo)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uv venv --python 3.12 piper-env && source piper-env/bin/activate
uv pip install piper-tts
python -m piper.download_voices de_DE-thorsten-high
python -m piper -m de_DE-thorsten-high -f hallo.wav -- 'Hallo, das ist eine Testansage.'
# Ergebnis: hallo.wav im aktuellen Ordner
```

### Windows

```powershell
# Einmalig: uv installieren (Paketmanager für Python)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
$env:Path = "$HOME\.local\bin;$env:Path"
uv venv --python 3.12 piper-env
uv pip install --python piper-env piper-tts
.\piper-env\Scripts\python.exe -m piper.download_voices de_DE-thorsten-high
.\piper-env\Scripts\python.exe -m piper -m de_DE-thorsten-high -f hallo.wav -- 'Hallo, das ist eine Testansage.'
# Ergebnis: hallo.wav im aktuellen Ordner
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/piper/

[Zurück zur Liste](../README.de.md)

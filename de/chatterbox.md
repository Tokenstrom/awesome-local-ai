# Chatterbox

**Ausdrucksstarke Stimmen in 23 Sprachen – und Stimmen klonen aus wenigen Sekunden Audio.**

Chatterbox von Resemble AI erzeugt sehr natürliche Sprache, auch auf Deutsch. Mit einer kurzen Sprachprobe imitiert es eine Stimme. Bitte nur Stimmen klonen, für die du die Erlaubnis hast.

- **Niveau:** Etwas Erfahrung
- **Hardware:** NVIDIA-GPU empfohlen, Colab T4 reicht
- **Lizenz:** MIT
- **Links:** [GitHub](https://github.com/resemble-ai/chatterbox) · [Hugging Face](https://huggingface.co/ResembleAI/chatterbox)

[In Google Colab ausprobieren (kostenlose GPU)](https://colab.research.google.com/github/tokenstrom/awesome-local-ai/blob/main/colab/chatterbox.ipynb)

## Installation

### Linux

```bash
# Einmalig: uv installieren (Paketmanager für Python, braucht kein sudo)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uv venv --python 3.11 cb-env && source cb-env/bin/activate
uv pip install chatterbox-tts "setuptools<81"    # setuptools: sonst fehlt pkg_resources
python -c "
import torchaudio as ta; from chatterbox.mtl_tts import ChatterboxMultilingualTTS
m = ChatterboxMultilingualTTS.from_pretrained(device='cuda')
ta.save('stimme.wav', m.generate('Hallo, ich bin eine KI-Stimme.', language_id='de'), m.sr)"
# Ergebnis: stimme.wav (erster Start lädt ca. 3 GB)
```

### macOS

```bash
# Einmalig: uv installieren (Paketmanager für Python, braucht kein sudo)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uv venv --python 3.11 cb-env && source cb-env/bin/activate
uv pip install chatterbox-tts "setuptools<81"    # setuptools: sonst fehlt pkg_resources
python -c "
import torchaudio as ta; from chatterbox.mtl_tts import ChatterboxMultilingualTTS
m = ChatterboxMultilingualTTS.from_pretrained(device='mps')
ta.save('stimme.wav', m.generate('Hallo, ich bin eine KI-Stimme.', language_id='de'), m.sr)"
# Ergebnis: stimme.wav (erster Start lädt ca. 3 GB)
```

### Windows

```powershell
# Einmalig: uv installieren (Paketmanager für Python)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
$env:Path = "$HOME\.local\bin;$env:Path"
uv venv --python 3.11 cb-env
uv pip install --python cb-env torch==2.6.0 torchaudio==2.6.0 --index-url https://download.pytorch.org/whl/cu124
uv pip install --python cb-env chatterbox-tts "setuptools<81"
.\cb-env\Scripts\python.exe -c "import torchaudio as ta; from chatterbox.mtl_tts import ChatterboxMultilingualTTS; m = ChatterboxMultilingualTTS.from_pretrained(device='cuda'); ta.save('stimme.wav', m.generate('Hallo, ich bin eine KI-Stimme.', language_id='de'), m.sr)"
# Ergebnis: stimme.wav (erster Start lädt ca. 3 GB)
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/chatterbox/

[Zurück zur Liste](../README.de.md)

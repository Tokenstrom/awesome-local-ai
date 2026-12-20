# faster-whisper

**Spracherkennung mit Whisper – bis zu viermal schneller, für eigene Skripte.**

faster-whisper transkribiert Audio sehr genau in fast jeder Sprache. Ideal, wenn du viele Dateien automatisch verarbeiten willst.

- **Niveau:** Etwas Erfahrung
- **Hardware:** CPU geht (int8), NVIDIA-GPU deutlich schneller
- **Lizenz:** MIT
- **Links:** [GitHub](https://github.com/SYSTRAN/faster-whisper)

[In Google Colab ausprobieren (kostenlose GPU)](https://colab.research.google.com/github/tokenstrom/awesome-local-ai/blob/main/colab/faster-whisper.ipynb)

## Installation

### Linux

```bash
# Einmalig: uv installieren (Paketmanager für Python, braucht kein sudo)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uv venv --python 3.12 whisper-env && source whisper-env/bin/activate
uv pip install faster-whisper "av<19"    # av 19 ist mit faster-whisper 1.2 inkompatibel
python -c "
from faster_whisper import WhisperModel
m = WhisperModel('large-v3-turbo', device='cpu', compute_type='int8')
segs, info = m.transcribe('aufnahme.mp3', language='de')
print(''.join(s.text for s in segs))"
# aufnahme.mp3 = deine Datei (mp3, wav, m4a, mp4 …). Der erste Start lädt ca. 1,6 GB.
```

### macOS

```bash
# Einmalig: uv installieren (Paketmanager für Python, braucht kein sudo)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uv venv --python 3.12 whisper-env && source whisper-env/bin/activate
uv pip install faster-whisper "av<19"    # av 19 ist mit faster-whisper 1.2 inkompatibel
python -c "
from faster_whisper import WhisperModel
m = WhisperModel('large-v3-turbo', device='cpu', compute_type='int8')
segs, info = m.transcribe('aufnahme.mp3', language='de')
print(''.join(s.text for s in segs))"
# aufnahme.mp3 = deine Datei (mp3, wav, m4a, mp4 …). Der erste Start lädt ca. 1,6 GB.
```

### Windows

```powershell
# Einmalig: uv installieren (Paketmanager für Python)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
$env:Path = "$HOME\.local\bin;$env:Path"
uv venv --python 3.12 whisper-env
uv pip install --python whisper-env faster-whisper "av<19"
.\whisper-env\Scripts\python.exe -c "from faster_whisper import WhisperModel; m = WhisperModel('large-v3-turbo', device='cpu', compute_type='int8'); segs, info = m.transcribe('aufnahme.mp3', language='de'); print(''.join(s.text for s in segs))"
# aufnahme.mp3 = deine Datei (mp3, wav, m4a, mp4 …). Der erste Start lädt ca. 1,6 GB.
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/faster-whisper/

[Zurück zur Liste](../README.de.md)

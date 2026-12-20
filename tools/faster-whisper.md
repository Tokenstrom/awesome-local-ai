# faster-whisper

**Speech recognition with Whisper – up to four times faster, for your own scripts.**

faster-whisper transcribes audio with high accuracy in almost any language. Ideal if you want to process lots of files automatically.

- **Level:** Some experience
- **Hardware:** CPU works (int8), NVIDIA GPU is much faster
- **License:** MIT
- **Links:** [GitHub](https://github.com/SYSTRAN/faster-whisper)

[Try it in Google Colab (free GPU)](https://colab.research.google.com/github/tokenstrom/awesome-local-ai/blob/main/colab/faster-whisper.ipynb)

## Install

### Linux

```bash
# One-time setup: install uv (Python package manager, no sudo needed)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uv venv --python 3.12 whisper-env && source whisper-env/bin/activate
uv pip install faster-whisper "av<19"    # av 19 is incompatible with faster-whisper 1.2
python -c "
from faster_whisper import WhisperModel
m = WhisperModel('large-v3-turbo', device='cpu', compute_type='int8')
segs, info = m.transcribe('aufnahme.mp3', language='de')
print(''.join(s.text for s in segs))"
# aufnahme.mp3 = your file (mp3, wav, m4a, mp4 …). The first run downloads about 1.6 GB.
```

### macOS

```bash
# One-time setup: install uv (Python package manager, no sudo needed)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uv venv --python 3.12 whisper-env && source whisper-env/bin/activate
uv pip install faster-whisper "av<19"    # av 19 is incompatible with faster-whisper 1.2
python -c "
from faster_whisper import WhisperModel
m = WhisperModel('large-v3-turbo', device='cpu', compute_type='int8')
segs, info = m.transcribe('aufnahme.mp3', language='de')
print(''.join(s.text for s in segs))"
# aufnahme.mp3 = your file (mp3, wav, m4a, mp4 …). The first run downloads about 1.6 GB.
```

### Windows

```powershell
# One-time setup: install uv (Python package manager)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
$env:Path = "$HOME\.local\bin;$env:Path"
uv venv --python 3.12 whisper-env
uv pip install --python whisper-env faster-whisper "av<19"
.\whisper-env\Scripts\python.exe -c "from faster_whisper import WhisperModel; m = WhisperModel('large-v3-turbo', device='cpu', compute_type='int8'); segs, info = m.transcribe('aufnahme.mp3', language='de'); print(''.join(s.text for s in segs))"
# aufnahme.mp3 = your file (mp3, wav, m4a, mp4 …). The first run downloads about 1.6 GB.
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/faster-whisper/

[Back to the list](../README.md)

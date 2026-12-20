# Chatterbox

**Expressive voices in 23 languages – and voice cloning from just a few seconds of audio.**

Chatterbox from Resemble AI produces very natural-sounding speech, including in German. Give it a short voice sample and it imitates the voice. Only clone voices you have permission to use.

- **Level:** Some experience
- **Hardware:** NVIDIA GPU recommended, Colab T4 is enough
- **License:** MIT
- **Links:** [GitHub](https://github.com/resemble-ai/chatterbox) · [Hugging Face](https://huggingface.co/ResembleAI/chatterbox)

[Try it in Google Colab (free GPU)](https://colab.research.google.com/github/tokenstrom/awesome-local-ai/blob/main/colab/chatterbox.ipynb)

## Install

### Linux

```bash
# One-time setup: install uv (Python package manager, no sudo needed)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uv venv --python 3.11 cb-env && source cb-env/bin/activate
uv pip install chatterbox-tts "setuptools<81"    # setuptools: otherwise pkg_resources is missing
python -c "
import torchaudio as ta; from chatterbox.mtl_tts import ChatterboxMultilingualTTS
m = ChatterboxMultilingualTTS.from_pretrained(device='cuda')
ta.save('stimme.wav', m.generate('Hallo, ich bin eine KI-Stimme.', language_id='de'), m.sr)"
# Result: stimme.wav (the first run downloads about 3 GB)
```

### macOS

```bash
# One-time setup: install uv (Python package manager, no sudo needed)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uv venv --python 3.11 cb-env && source cb-env/bin/activate
uv pip install chatterbox-tts "setuptools<81"    # setuptools: otherwise pkg_resources is missing
python -c "
import torchaudio as ta; from chatterbox.mtl_tts import ChatterboxMultilingualTTS
m = ChatterboxMultilingualTTS.from_pretrained(device='mps')
ta.save('stimme.wav', m.generate('Hallo, ich bin eine KI-Stimme.', language_id='de'), m.sr)"
# Result: stimme.wav (the first run downloads about 3 GB)
```

### Windows

```powershell
# One-time setup: install uv (Python package manager)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
$env:Path = "$HOME\.local\bin;$env:Path"
uv venv --python 3.11 cb-env
uv pip install --python cb-env torch==2.6.0 torchaudio==2.6.0 --index-url https://download.pytorch.org/whl/cu124
uv pip install --python cb-env chatterbox-tts "setuptools<81"
.\cb-env\Scripts\python.exe -c "import torchaudio as ta; from chatterbox.mtl_tts import ChatterboxMultilingualTTS; m = ChatterboxMultilingualTTS.from_pretrained(device='cuda'); ta.save('stimme.wav', m.generate('Hallo, ich bin eine KI-Stimme.', language_id='de'), m.sr)"
# Result: stimme.wav (the first run downloads about 3 GB)
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/chatterbox/

[Back to the list](../README.md)

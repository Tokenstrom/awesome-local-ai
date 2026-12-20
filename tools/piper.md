# Piper

**Fast, natural-sounding text-to-speech voices – including German, no graphics card needed.**

Piper turns text into speech and even runs on a Raspberry Pi. There are many German voices, for example "thorsten".

- **Level:** Beginner
- **Hardware:** CPU is enough
- **License:** GPL-3.0
- **Links:** [GitHub](https://github.com/OHF-Voice/piper1-gpl) · [Hugging Face](https://huggingface.co/rhasspy/piper-voices)

[Try it in Google Colab (free GPU)](https://colab.research.google.com/github/tokenstrom/awesome-local-ai/blob/main/colab/piper.ipynb)

## Install

### Linux

```bash
# One-time setup: install uv (package manager for Python, no sudo needed)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uv venv --python 3.12 piper-env && source piper-env/bin/activate
uv pip install piper-tts
python -m piper.download_voices de_DE-thorsten-high
python -m piper -m de_DE-thorsten-high -f hallo.wav -- 'Hallo, das ist eine Testansage.'
# Result: hallo.wav in the current folder
```

### macOS

```bash
# One-time setup: install uv (package manager for Python, no sudo needed)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uv venv --python 3.12 piper-env && source piper-env/bin/activate
uv pip install piper-tts
python -m piper.download_voices de_DE-thorsten-high
python -m piper -m de_DE-thorsten-high -f hallo.wav -- 'Hallo, das ist eine Testansage.'
# Result: hallo.wav in the current folder
```

### Windows

```powershell
# One-time setup: install uv (package manager for Python)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
$env:Path = "$HOME\.local\bin;$env:Path"
uv venv --python 3.12 piper-env
uv pip install --python piper-env piper-tts
.\piper-env\Scripts\python.exe -m piper.download_voices de_DE-thorsten-high
.\piper-env\Scripts\python.exe -m piper -m de_DE-thorsten-high -f hallo.wav -- 'Hallo, das ist eine Testansage.'
# Result: hallo.wav in the current folder
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/piper/

[Back to the list](../README.md)

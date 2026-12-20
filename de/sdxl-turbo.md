# SDXL Turbo

**Bilder aus Text in unter einer Sekunde – perfekt zum Reinschnuppern in Colab.**

SDXL Turbo erzeugt ein Bild in einem einzigen Rechenschritt. Ideal, um Bild-KI kostenlos in Google Colab auszuprobieren.
Lizenz: nur nicht-kommerzielle Nutzung.

- **Niveau:** Einsteiger
- **Hardware:** ab 8 GB VRAM, Colab T4 reicht
- **Lizenz:** Stability AI Non-Commercial
- **Links:** [Hugging Face](https://huggingface.co/stabilityai/sdxl-turbo)

[In Google Colab ausprobieren (kostenlose GPU)](https://colab.research.google.com/github/tokenstrom/awesome-local-ai/blob/main/colab/sdxl-turbo.ipynb)

## Installation

### Linux

```bash
# Einmalig: uv installieren (Paketmanager für Python, braucht kein sudo)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uv venv --python 3.12 sd-env && source sd-env/bin/activate
uv pip install torch diffusers transformers accelerate
python -c "
import torch; from diffusers import AutoPipelineForText2Image
p = AutoPipelineForText2Image.from_pretrained('stabilityai/sdxl-turbo', torch_dtype=torch.float16, variant='fp16').to('cuda')
p(prompt='Ein Fuchs im Schnee, Fotografie', num_inference_steps=1, guidance_scale=0.0).images[0].save('bild.png')"
# Ergebnis: bild.png im aktuellen Ordner (erster Start lädt ca. 7 GB)
```

### macOS

```bash
# Einmalig: uv installieren (Paketmanager für Python, braucht kein sudo)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uv venv --python 3.12 sd-env && source sd-env/bin/activate
uv pip install torch diffusers transformers accelerate
python -c "
import torch; from diffusers import AutoPipelineForText2Image
p = AutoPipelineForText2Image.from_pretrained('stabilityai/sdxl-turbo', torch_dtype=torch.float16, variant='fp16').to('mps')
p(prompt='Ein Fuchs im Schnee, Fotografie', num_inference_steps=1, guidance_scale=0.0).images[0].save('bild.png')"
# Ergebnis: bild.png im aktuellen Ordner (erster Start lädt ca. 7 GB)
```

### Windows

```powershell
# Einmalig: uv installieren (Paketmanager für Python)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
$env:Path = "$HOME\.local\bin;$env:Path"
uv venv --python 3.12 sd-env
uv pip install --python sd-env torch --index-url https://download.pytorch.org/whl/cu128
uv pip install --python sd-env diffusers transformers accelerate
.\sd-env\Scripts\python.exe -c "import torch; from diffusers import AutoPipelineForText2Image; p = AutoPipelineForText2Image.from_pretrained('stabilityai/sdxl-turbo', torch_dtype=torch.float16, variant='fp16').to('cuda'); p(prompt='Ein Fuchs im Schnee, Fotografie', num_inference_steps=1, guidance_scale=0.0).images[0].save('bild.png')"
# Ergebnis: bild.png im aktuellen Ordner (erster Start lädt ca. 7 GB)
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/sdxl-turbo/

[Zurück zur Liste](../README.de.md)

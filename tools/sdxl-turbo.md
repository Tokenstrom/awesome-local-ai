# SDXL Turbo

**Images from text in under a second – perfect for a first taste in Colab.**

SDXL Turbo generates an image in a single computation step. It's ideal for trying out image AI for free in Google Colab.
License: non-commercial use only.

- **Level:** Beginner
- **Hardware:** 8 GB VRAM or more, Colab T4 is enough
- **License:** Stability AI Non-Commercial
- **Links:** [Hugging Face](https://huggingface.co/stabilityai/sdxl-turbo)

[Try it in Google Colab (free GPU)](https://colab.research.google.com/github/tokenstrom/awesome-local-ai/blob/main/colab/sdxl-turbo.ipynb)

## Install

### Linux

```bash
# One-time setup: install uv (package manager for Python, no sudo needed)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uv venv --python 3.12 sd-env && source sd-env/bin/activate
uv pip install torch diffusers transformers accelerate
python -c "
import torch; from diffusers import AutoPipelineForText2Image
p = AutoPipelineForText2Image.from_pretrained('stabilityai/sdxl-turbo', torch_dtype=torch.float16, variant='fp16').to('cuda')
p(prompt='A fox in the snow, photograph', num_inference_steps=1, guidance_scale=0.0).images[0].save('image.png')"
# Result: image.png in the current folder (first run downloads about 7 GB)
```

### macOS

```bash
# One-time setup: install uv (package manager for Python, no sudo needed)
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
uv venv --python 3.12 sd-env && source sd-env/bin/activate
uv pip install torch diffusers transformers accelerate
python -c "
import torch; from diffusers import AutoPipelineForText2Image
p = AutoPipelineForText2Image.from_pretrained('stabilityai/sdxl-turbo', torch_dtype=torch.float16, variant='fp16').to('mps')
p(prompt='A fox in the snow, photograph', num_inference_steps=1, guidance_scale=0.0).images[0].save('image.png')"
# Result: image.png in the current folder (first run downloads about 7 GB)
```

### Windows

```powershell
# One-time setup: install uv (package manager for Python)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
$env:Path = "$HOME\.local\bin;$env:Path"
uv venv --python 3.12 sd-env
uv pip install --python sd-env torch --index-url https://download.pytorch.org/whl/cu128
uv pip install --python sd-env diffusers transformers accelerate
.\sd-env\Scripts\python.exe -c "import torch; from diffusers import AutoPipelineForText2Image; p = AutoPipelineForText2Image.from_pretrained('stabilityai/sdxl-turbo', torch_dtype=torch.float16, variant='fp16').to('cuda'); p(prompt='A fox in the snow, photograph', num_inference_steps=1, guidance_scale=0.0).images[0].save('image.png')"
# Result: image.png in the current folder (first run downloads about 7 GB)
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/sdxl-turbo/

[Back to the list](../README.md)

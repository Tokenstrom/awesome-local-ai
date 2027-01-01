# VoxCPM2

**Clone voices or invent new ones from a description – in 30 languages, including English and German, with a browser interface.**

VoxCPM2 reads text aloud in a natural voice at 48 kHz quality. Simply describe the voice you want in words, or clone one from a short recording – only with the person's consent, please. You need Python 3.10 to 3.12 and Git. The interface runs locally in your browser, and the model, several GB in size, is downloaded on first launch.

- **Level:** Some experience
- **Hardware:** NVIDIA GPU with approx. 8 GB VRAM recommended · Apple Silicon possible · CPU works but is slow
- **License:** Apache-2.0
- **Links:** [Website](https://voxcpm.readthedocs.io) · [GitHub](https://github.com/OpenBMB/VoxCPM) · [Hugging Face](https://huggingface.co/openbmb/VoxCPM2)

## Install

### Linux

```bash
# Download the project
git clone https://github.com/OpenBMB/VoxCPM.git
cd VoxCPM

# Install (Python 3.10 to 3.12)
pip install -e .

# Start the interface, then open http://localhost:8808 in your browser
python app.py --port 8808
```

### macOS

```bash
# Download the project
git clone https://github.com/OpenBMB/VoxCPM.git
cd VoxCPM

# Install (Python 3.10 to 3.12)
pip install -e .

# Start the interface, then open http://localhost:8808 in your browser
python app.py --port 8808

# If you get errors on Apple Silicon, run it on the CPU instead:
# python app.py --device cpu
```

### Windows

```powershell
# First install FFmpeg and add it to your PATH (required according to the official FAQ)

# Download the project
git clone https://github.com/OpenBMB/VoxCPM.git
cd VoxCPM

# Install (Python 3.10 to 3.12)
pip install -e .

# Start the interface, then open http://localhost:8808 in your browser
python app.py --port 8808

# For Triton errors, see the official FAQ:
# https://voxcpm.readthedocs.io/en/latest/faq.html
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/voxcpm/

[Back to the list](../README.md)

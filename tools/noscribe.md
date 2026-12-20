# noScribe

**Transcribes interviews and conversations offline, identifies who's speaking and comes with its own correction editor.**

noScribe turns audio and video files into text. Whisper (faster-whisper) does the heavy lifting, and speaker detection also runs on your own machine. It was built by a social scientist for interview research, which is why it handles German well. The bundled noScribeEdit lets you play back the transcript and correct it. The installer already includes the AI models, so it weighs in at around 3 GB.

- **Level:** Beginner
- **Hardware:** CPU is enough · NVIDIA GPU (RTX 20xx+, 6 GB VRAM or more) is much faster · Mac: Apple Silicon, macOS 14 or later
- **License:** GPL-3.0
- **Links:** [Website](https://noscribe.de) · [GitHub](https://github.com/kaixxx/noScribe)

## Install

### Linux

```bash
# Download the CPU version: https://drive.switch.ch/index.php/s/BDC3gjBimW2Pj2p
# (for NVIDIA GPUs, use the CUDA version: https://drive.switch.ch/index.php/s/S53bWsBwmyBtdEz)
# Extract the archive (for the CUDA version, use the matching file name)
tar -xzvf noScribe_cpu_linux_amd64.tar.gz
# Change into the extracted folder and launch
cd noScribe*
./noScribe
```

### macOS

```bash
# Download the version for Apple Silicon (M-series chips):
# https://drive.switch.ch/index.php/s/otF4MedAW6ymY4R
# Open the DMG and drag noScribe and noScribeEdit into the Applications folder
# Then launch both apps from the Applications folder
# Note: Intel Macs are only supported by the older version 0.6
```

### Windows

```powershell
# Download the standard version: https://drive.switch.ch/index.php/s/KLcsdKDygXaQdXp
# (with an NVIDIA GPU and the CUDA Toolkit: https://drive.switch.ch/index.php/s/sEd9ks6yCqQ3xEr)
# Run the installer (this can take a few minutes)
# If SmartScreen warns about an unknown publisher: "More info" > "Run anyway"
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/noscribe/

[Back to the list](../README.md)

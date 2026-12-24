# KoboldCpp

**Launch a single file and chat locally – with image, speech and music features included.**

KoboldCpp is a single-file application based on llama.cpp that runs GGUF language models locally with a web interface. All you need is the program file and a downloaded GGUF model. Besides chat, it comes with speech recognition (Whisper), speech output (e.g. Kokoro) and music generation (ACE Step).

- **Level:** Some experience
- **Hardware:** CPU is enough · GPU speeds things up considerably · Apple Silicon supported
- **License:** AGPL-3.0
- **Links:** [Website](https://github.com/LostRuins/koboldcpp) · [GitHub](https://github.com/LostRuins/koboldcpp)

## Install

### Linux

```bash
# Download, make executable and start (the launcher opens)
curl -fLo koboldcpp-linux-x64 https://github.com/LostRuins/koboldcpp/releases/latest/download/koboldcpp-linux-x64 && chmod +x koboldcpp-linux-x64 && ./koboldcpp-linux-x64
# Or start directly with a GGUF model you've already downloaded (web UI: http://localhost:5001)
./koboldcpp-linux-x64 --model /pfad/zu/modell.gguf
```

### macOS

```bash
# Download koboldcpp-mac-arm64 from https://github.com/LostRuins/koboldcpp/releases/latest, then in your download folder:
chmod +x koboldcpp-mac-arm64
./koboldcpp-mac-arm64
# Or with a model (web UI: http://localhost:5001)
./koboldcpp-mac-arm64 --model /pfad/zu/modell.gguf
```

### Windows

```powershell
# Download and start (the launcher opens)
cmd /c "curl -fLo koboldcpp.exe https://github.com/LostRuins/koboldcpp/releases/latest/download/koboldcpp.exe && koboldcpp.exe"
# Or start directly with a GGUF model you've already downloaded (web UI: http://localhost:5001)
koboldcpp.exe --model "C:\Models\modell.gguf"
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/koboldcpp/

[Back to the list](../README.md)

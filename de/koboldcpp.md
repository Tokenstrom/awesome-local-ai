# KoboldCpp

**Eine einzelne Datei starten und lokal chatten – inklusive Bild-, Sprach- und Musikfunktionen.**

KoboldCpp ist eine Ein-Datei-Anwendung auf Basis von llama.cpp, die GGUF-Sprachmodelle mit Web-Oberfläche lokal ausführt. Du brauchst nur die Programmdatei und ein heruntergeladenes GGUF-Modell. Neben Chat bringt es Spracherkennung (Whisper), Sprachausgabe (z. B. Kokoro) und Musikgenerierung (ACE Step) mit.

- **Niveau:** Etwas Erfahrung
- **Hardware:** CPU reicht · GPU beschleunigt deutlich · Apple Silicon unterstützt
- **Lizenz:** AGPL-3.0
- **Links:** [Website](https://github.com/LostRuins/koboldcpp) · [GitHub](https://github.com/LostRuins/koboldcpp)

## Installation

### Linux

```bash
# Herunterladen, ausführbar machen und starten (Launcher öffnet sich)
curl -fLo koboldcpp-linux-x64 https://github.com/LostRuins/koboldcpp/releases/latest/download/koboldcpp-linux-x64 && chmod +x koboldcpp-linux-x64 && ./koboldcpp-linux-x64
# Oder direkt mit einem zuvor geladenen GGUF-Modell (Web-UI: http://localhost:5001)
./koboldcpp-linux-x64 --model /pfad/zu/modell.gguf
```

### macOS

```bash
# koboldcpp-mac-arm64 von https://github.com/LostRuins/koboldcpp/releases/latest laden, dann im Download-Ordner:
chmod +x koboldcpp-mac-arm64
./koboldcpp-mac-arm64
# Oder mit Modell (Web-UI: http://localhost:5001)
./koboldcpp-mac-arm64 --model /pfad/zu/modell.gguf
```

### Windows

```powershell
# Herunterladen und starten (Launcher öffnet sich)
cmd /c "curl -fLo koboldcpp.exe https://github.com/LostRuins/koboldcpp/releases/latest/download/koboldcpp.exe && koboldcpp.exe"
# Oder direkt mit einem zuvor geladenen GGUF-Modell (Web-UI: http://localhost:5001)
koboldcpp.exe --model "C:\Models\modell.gguf"
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/koboldcpp/

[Zurück zur Liste](../README.de.md)

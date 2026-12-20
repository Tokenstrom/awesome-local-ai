# Llama App (Hugging Face)

**Die offizielle Desktop-App zu llama.cpp: Modell aussuchen, mit einem Klick laden und lokal chatten.**

Llama App bringt die Engine llama.cpp als kleine App in die Menüleiste (Mac) oder den Infobereich (Windows 11). Du wählst ein empfohlenes Modell vom Hugging Face Hub, lädst es mit einem Klick herunter und chattest über eine Weboberfläche, ganz ohne Cloud und Konto. Auf Linux und für Fans der Kommandozeile gibt es den Befehl „llama“, der Modelle direkt von Hugging Face startet und auf Wunsch eine OpenAI-kompatible Schnittstelle bereitstellt.

- **Niveau:** Einsteiger
- **Hardware:** CPU reicht für kleine Modelle · ab 16 GB RAM oder GPU deutlich angenehmer
- **Lizenz:** MIT (llama.cpp und Llama Windows)
- **Links:** [Website](https://llama.app/) · [GitHub](https://github.com/ggml-org/Llama-Windows)

## Installation

### Linux

```bash
# Kommandozeilen-Version installieren (eine Desktop-App für Linux gibt es noch nicht)
curl -LsSf https://llama.app/install.sh | sh
# In einem neuen Terminal prüfen, ob alles geklappt hat
llama --version
# Im Terminal mit einem Modell chatten
llama cli -hf LiquidAI/LFM3-Omni-2B-GGUF
# Oder: Weboberfläche und OpenAI-kompatible API starten
llama serve -hf LiquidAI/LFM3-Omni-2B-GGUF
```

### macOS

```bash
# Desktop-App herunterladen und installieren (sitzt danach in der Menüleiste):
# https://llama.app/download/mac
# Alternativ nur die Kommandozeile installieren
curl -LsSf https://llama.app/install.sh | sh
# In einem neuen Terminal prüfen
llama --version
```

### Windows

```powershell
# Desktop-App für Windows 11 herunterladen (sitzt danach im Infobereich):
# https://llama.app/download/windows
# (alternativ .msixbundle von https://github.com/ggml-org/Llama-Windows/releases doppelklicken)
# Oder nur die Kommandozeile in PowerShell installieren
irm https://llama.app/install.ps1 | iex
# In einem neuen Terminal prüfen
llama --version
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/llama-app/

[Zurück zur Liste](../README.de.md)

# Atomic Chat

**Desktop-App für lokale Sprachmodelle mit eingebauter Modellsuche, Bild- und Audio-Studio und Agenten-Start per Klick**

Mit Atomic Chat lädst du offene Modelle wie Qwen, Gemma, Llama oder Mistral direkt von Hugging Face und chattest privat auf deinem eigenen Rechner. Unterstützt werden GGUF und MLX. Die App bringt über ein Dutzend Inferenz-Engines mit, darunter llama.cpp, MLX und vLLM. Dazu kommen eine OpenAI-kompatible Schnittstelle auf localhost, MCP-Unterstützung und Coding-Agenten wie OpenCode, die du per Klick startest. Cloud-Anbieter kannst du optional mit eigenem Schlüssel dazunehmen.

- **Niveau:** Einsteiger
- **Hardware:** CPU reicht für kleine Modelle · 8 GB RAM für 3B, 16 GB für 7B, 32 GB für 13B · GPU (Vulkan/Metal) beschleunigt
- **Lizenz:** Apache-2.0
- **Links:** [Website](https://github.com/AtomicBot-ai/Atomic-Chat) · [GitHub](https://github.com/AtomicBot-ai/Atomic-Chat)

## Installation

### Linux

```bash
# Variante A: AppImage von github.com/AtomicBot-ai/Atomic-Chat/releases herunterladen, dann:
chmod +x Atomic.Chat_*_amd64.AppImage
./Atomic.Chat_*_amd64.AppImage
# Falls nach FUSE gefragt wird (Debian/Ubuntu):
sudo apt install fuse libfuse2

# Variante B: Paketquelle für Debian/Ubuntu einrichten (Updates kommen dann über apt)
curl -fsSL https://atomic-chat-packages.fsn1.your-objectstorage.com/atomic-chat.gpg | sudo tee /usr/share/keyrings/atomic-chat-app.gpg >/dev/null
echo "deb [signed-by=/usr/share/keyrings/atomic-chat-app.gpg] https://atomic-chat-packages.fsn1.your-objectstorage.com/deb stable main" | sudo tee /etc/apt/sources.list.d/atomic-chat-app.list
sudo apt update && sudo apt install atomic-chat

# Fedora 40+:
sudo curl -fsSL -o /etc/yum.repos.d/atomic-chat-app.repo https://atomic-chat-packages.fsn1.your-objectstorage.com/rpm/atomic-chat.repo
sudo dnf install atomic-chat

# Arch Linux (AUR):
yay -S atomic-chat-bin
```

### macOS

```bash
# Ab macOS 13.6: die neueste Mac-Datei (universal) unter github.com/AtomicBot-ai/Atomic-Chat/releases herunterladen
# Datei öffnen und Atomic Chat in den Ordner „Programme“ ziehen, dann starten
```

### Windows

```powershell
# Windows 10/11: den Installer (x64-setup.exe) unter github.com/AtomicBot-ai/Atomic-Chat/releases herunterladen
# Installer per Doppelklick ausführen und Atomic Chat aus dem Startmenü öffnen
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/atomic-chat/

[Zurück zur Liste](../README.de.md)

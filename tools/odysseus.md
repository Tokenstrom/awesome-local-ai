# Odysseus

**Self-hosted AI workspace with chat, agents, research, documents, email and notes.**

Odysseus is PewDiePie's open-source alternative to ChatGPT subscriptions. You chat with local models or through your own API keys, have agents carry out multi-step web research and compare models blind, side by side. There's also a document editor, an email inbox with summaries, plus notes, tasks and a calendar. The “Cookbook” recommends models that suit your hardware and downloads them for you. All data stays on your machine.

- **Level:** Some experience
- **Hardware:** CPU is enough for small models · GPU (NVIDIA/AMD) much faster
- **License:** AGPL-3.0-or-later
- **Links:** [GitHub](https://github.com/odysseus-dev/odysseus)

## Install

### Linux

```bash
# Option 1: Docker (recommended)
git clone https://github.com/odysseus-dev/odysseus.git
cd odysseus
cp .env.example .env       # optional
docker compose up -d --build
# Get the admin password from the logs:
docker compose logs odysseus
# Then open your browser (you'll find the address in the README or the setup guide)

# Option 2: native (requires Python 3.11+, plus tmux for the Cookbook)
git clone https://github.com/odysseus-dev/odysseus.git
cd odysseus
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python setup.py
python -m uvicorn app:app --host 127.0.0.1 --port 7000
# Then open in your browser: http://localhost:7000
```

### macOS

```bash
# Quick route: the script installs the dependencies via Homebrew and starts everything
git clone https://github.com/odysseus-dev/odysseus.git
cd odysseus
./start-macos.sh
# Then open in your browser: http://127.0.0.1:7860
# Note: Docker on a Mac can't use the Metal GPU, so running natively is the better choice
```

### Windows

```powershell
# Requires Python 3.11+; Git for Windows recommended (for Cookbook downloads and the agent terminal)
git clone https://github.com/odysseus-dev/odysseus.git
cd odysseus
# Launch script (you can run it as often as you like)
powershell -ExecutionPolicy Bypass -File .\launch-windows.ps1
# Then open http://localhost:7000 and log in with the generated admin password
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/odysseus/

[Back to the list](../README.md)

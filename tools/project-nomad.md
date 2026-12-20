# Project NOMAD

**Your own offline server with Wikipedia, maps and a local AI assistant, and it keeps running without any internet at all.**

Project NOMAD turns a Debian or Ubuntu machine into your own knowledge server. You get offline Wikipedia via Kiwix, maps, and an AI chat powered by Ollama that you can also feed your own documents. Everything runs in the browser at localhost:8080. Once it's installed, it works without an internet connection, and other devices on your home network can use it too.

- **Level:** Some experience
- **Hardware:** Without AI: 4 GB RAM, 5–10 GB storage · with the AI Assistant: around 25 GB storage or more · recommended: 32 GB RAM and a GPU like the RTX 3060
- **License:** Apache-2.0
- **Links:** [GitHub](https://github.com/Crosstalk-Solutions/project-nomad)

## Install

### Linux

```bash
# Debian-based systems only (recommended: Ubuntu 26.04 LTS; Ubuntu 24.04 LTS and Debian 12 also work)
# Install curl, download the install script and run it with root privileges
sudo apt-get update && \
sudo apt-get install -y curl && \
curl -fsSL https://raw.githubusercontent.com/Crosstalk-Solutions/project-nomad/refs/heads/main/install/install_nomad.sh \
  -o install_nomad.sh && \
sudo bash install_nomad.sh
# Then open in your browser: http://localhost:8080
# From another device on the network: http://IP-OF-THE-MACHINE:8080
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/project-nomad/

[Back to the list](../README.md)

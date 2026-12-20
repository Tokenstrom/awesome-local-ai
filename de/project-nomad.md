# Project NOMAD

**Dein Offline-Server mit Wikipedia, Karten und lokalem KI-Assistenten – läuft auch ganz ohne Internet.**

Project NOMAD richtet auf einem Debian- oder Ubuntu-Rechner einen eigenen Wissensserver ein. Du bekommst Wikipedia offline über Kiwix, Karten und einen KI-Chat über Ollama, in den du auch eigene Dokumente hochladen kannst. Alles läuft im Browser unter localhost:8080 und funktioniert nach der Installation ohne Internetverbindung, auch von anderen Geräten im Heimnetz aus.

- **Niveau:** Etwas Erfahrung
- **Hardware:** Ohne KI: 4 GB RAM, 5–10 GB Speicher · mit KI-Assistent ab ca. 25 GB Speicher · empfohlen: 32 GB RAM und eine GPU wie die RTX 3060
- **Lizenz:** Apache-2.0
- **Links:** [GitHub](https://github.com/Crosstalk-Solutions/project-nomad)

## Installation

### Linux

```bash
# Nur für Debian-basierte Systeme (empfohlen: Ubuntu 26.04 LTS, auch Ubuntu 24.04 LTS und Debian 12)
# curl installieren, Installationsskript laden und mit Root-Rechten ausführen
sudo apt-get update && \
sudo apt-get install -y curl && \
curl -fsSL https://raw.githubusercontent.com/Crosstalk-Solutions/project-nomad/refs/heads/main/install/install_nomad.sh \
  -o install_nomad.sh && \
sudo bash install_nomad.sh
# Danach im Browser öffnen: http://localhost:8080
# Von einem anderen Gerät im Netz aus: http://IP-DES-RECHNERS:8080
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/project-nomad/

[Zurück zur Liste](../README.de.md)

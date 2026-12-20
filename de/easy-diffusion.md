# Easy Diffusion

**Bilder aus Text per Ein-Klick-Installer erzeugen – im Browser bedienbar, komplett offline auf deinem Rechner.**

Easy Diffusion erzeugt aus Textbeschreibungen Bilder, ganz ohne Cloud. Du bedienst es über eine übersichtliche Oberfläche im Browser. Der Installer lädt alles Nötige selbst herunter, du musst also nichts in Python einrichten. Die neue v4-Engine baut auf stable-diffusion.cpp auf und kann aktuelle Modelle wie Flux 1 und 2, Z-Image, Lumina und quantisierte Varianten ausführen, auch auf schwächeren Grafikkarten oder nur mit der CPU.

- **Niveau:** Einsteiger
- **Hardware:** CPU reicht (langsam) · NVIDIA/AMD-GPU ab 2 GB VRAM oder Apple M1–M4 · mind. 8 GB RAM, 25 GB frei
- **Lizenz:** MIT-ähnlich mit Nutzungsbeschränkungen (CreativeML Open RAIL-M)
- **Links:** [Website](https://easydiffusion.github.io/) · [GitHub](https://github.com/easydiffusion/easydiffusion)

## Installation

### Linux

```bash
# Easy-Diffusion-Linux.zip herunterladen
wget https://github.com/easydiffusion/easydiffusion/releases/latest/download/Easy-Diffusion-Linux.zip
# Entpacken und in den Ordner wechseln
unzip Easy-Diffusion-Linux.zip
cd easy-diffusion
# Starten – beim ersten Mal wird alles Nötige installiert, danach öffnet sich die Oberfläche im Browser
./start.sh
# Alternativ: bash start.sh
```

### macOS

```bash
# Easy-Diffusion-Mac.zip herunterladen (Apple M1–M4 oder Intel-Mac mit AMD-Grafik)
curl -LO https://github.com/easydiffusion/easydiffusion/releases/latest/download/Easy-Diffusion-Mac.zip
# Entpacken und in den Ordner wechseln
unzip Easy-Diffusion-Mac.zip
cd easy-diffusion
# Starten – die Oberfläche öffnet sich danach im Browser
./start.sh
# Alternativ: bash start.sh
```

### Windows

```powershell
# Installer herunterladen und ausführen:
# https://github.com/easydiffusion/easydiffusion/releases/latest/download/Easy-Diffusion-Windows.exe
# Unter Windows 10 direkt auf oberster Laufwerksebene installieren, z. B. C:\EasyDiffusion (sonst gibt es Probleme mit zu langen Pfaden)
# Falls SmartScreen warnt: "Weitere Informationen" -> "Trotzdem ausführen"
# Danach "Easy Diffusion" über das Startmenü oder die Desktop-Verknüpfung starten
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/easy-diffusion/

[Zurück zur Liste](../README.de.md)

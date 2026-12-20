# OpenLess

**Taste halten, sprechen, loslassen: Deine Worte landen als sauberer Text direkt am Cursor in jeder App.**

OpenLess macht aus gesprochenen Gedanken aufgeräumten Text oder fertige KI-Prompts und tippt ihn dort ein, wo dein Cursor gerade steht. Du kannst eine lokale Offline-Engine wählen (z. B. Apple Speech, Windows Foundry, sherpa oder MLX) oder eigene Cloud-API-Schlüssel eintragen. Laut Projekt läuft es auf Wunsch zu 100 % offline. Es gibt fertige Installer für macOS, Windows und Linux, außerdem Apps für Android und iOS.

- **Niveau:** Einsteiger
- **Hardware:** CPU reicht · macOS ab 14, Windows 10/11 (64 Bit), Linux x86_64
- **Lizenz:** AGPL-3.0 (ab 2.0; 1.x unter MIT)
- **Links:** [Website](https://openless.top) · [GitHub](https://github.com/Open-Less/openless)

## Installation

### Linux

```bash
# .deb-Paket (Debian/Ubuntu) von der Release-Seite laden:
# https://github.com/Open-Less/openless/releases/latest
# Datei: OpenLess-Linux-egui-2.0.4-152-x86_64.deb
# Im Download-Ordner installieren:
sudo apt install ./OpenLess-Linux-egui-2.0.4-152-x86_64.deb
# Für Fedora & Co. gibt es stattdessen die .rpm-Datei:
# OpenLess-Linux-egui-2.0.4-152-x86_64.rpm
```

### macOS

```bash
# DMG von der Release-Seite laden (macOS 14 oder neuer):
# https://github.com/Open-Less/openless/releases/latest
# Apple Silicon: OpenLess_2.0.4_aarch64.dmg · Intel: OpenLess_2.0.4_x64.dmg
# DMG öffnen und OpenLess in den Programme-Ordner ziehen.
# Meldet macOS, die App sei „beschädigt“ (nicht notarisiert), dann:
xattr -cr /Applications/OpenLess.app
```

### Windows

```powershell
# Installer von der Release-Seite laden (Windows 10/11, 64 Bit):
# https://github.com/Open-Less/openless/releases/latest
# Empfohlen: OpenLess_2.0.4_x64-setup.exe (alternativ: OpenLess_2.0.4_x64_en-US.msi)
# Doppelklick und installieren. Der Installer ist nicht signiert:
# Warnt SmartScreen, wähle „Weitere Informationen“ → „Trotzdem ausführen“.
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/openless/

[Zurück zur Liste](../README.de.md)

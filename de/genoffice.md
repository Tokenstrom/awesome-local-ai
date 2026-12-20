# GenOffice

**Freie Office-Suite mit eingebautem KI-Assistenten – Word, Excel, PowerPoint und PDF, auch mit lokalen Modellen.**

GenOffice bringt Editoren für Texte, Tabellen, Folien, PDF, Markdown und HTML mit und bearbeitet echte .docx-, .xlsx- und .pptx-Dateien. Die eingebaute KI schlägt Änderungen im Dokument selbst vor, als nachverfolgbare Änderungen. Sie wandelt PDFs in Word um und beantwortet Fragen zu deinen Dateien. Du meldest dich bei Genspark an oder nutzt einen eigenen API-Schlüssel bzw. einen lokalen OpenAI-kompatiblen Server wie Ollama oder LM Studio; deine Dateien bleiben auf deiner Festplatte.

- **Niveau:** Einsteiger
- **Hardware:** CPU reicht · für lokale KI zusätzlich ein Modellserver wie Ollama
- **Lizenz:** Apache-2.0 (Ordner ee/ unter Enterprise-Lizenz)
- **Links:** [GitHub](https://github.com/genspark-ai/genoffice)

## Installation

### Linux

```bash
# Lade die passende Datei von https://github.com/genspark-ai/genoffice/releases herunter
# Ubuntu/Debian ab 22.04: .deb installieren (<version> durch die Versionsnummer ersetzen, z. B. 0.14.625)
sudo apt install ./genoffice_<version>_amd64.deb
# Fedora / RHEL:
sudo dnf install ./genoffice-<version>.x86_64.rpm
# openSUSE:
sudo zypper install ./genoffice-<version>.x86_64.rpm
# Andere Distributionen: AppImage (braucht FUSE 2; auf Ubuntu 24.04 heißt das Paket libfuse2t64)
sudo apt install libfuse2
chmod +x GenOffice-<version>.AppImage
./GenOffice-<version>.AppImage
```

### macOS

```bash
# Lade von https://github.com/genspark-ai/genoffice/releases die .dmg herunter (ab macOS 11)
# Apple Silicon: GenOffice-<version>-arm64.dmg · Intel-Mac: GenOffice-<version>.dmg
# .dmg öffnen und GenOffice in den Programme-Ordner ziehen (der Installer ist signiert)
```

### Windows

```powershell
# Lade von https://github.com/genspark-ai/genoffice/releases den Installer herunter (ab Windows 10)
# Normale PCs: GenOfficeSetup-v<version>-x64.exe
# Windows on Arm (Snapdragon X): GenOfficeSetup-v<version>-arm64.exe
# Installer per Doppelklick starten (er ist signiert)
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/genoffice/

[Zurück zur Liste](../README.de.md)

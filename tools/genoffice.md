# GenOffice

**Free office suite with a built-in AI assistant for Word, Excel, PowerPoint and PDF that also works with local models.**

GenOffice includes editors for documents, spreadsheets, slides, PDF, Markdown and HTML, and it works with real .docx, .xlsx and .pptx files. The built-in AI suggests edits right inside the document as tracked changes. It also converts PDFs to Word and answers questions about your files. You can sign in with Genspark, use your own API key, or connect a local OpenAI-compatible server like Ollama or LM Studio. Your files stay on your drive.

- **Level:** Beginner
- **Hardware:** CPU is enough · for local AI you also need a model server like Ollama
- **License:** Apache-2.0 (ee/ folder under an Enterprise license)
- **Links:** [GitHub](https://github.com/genspark-ai/genoffice)

## Install

### Linux

```bash
# Download the right file from https://github.com/genspark-ai/genoffice/releases
# Ubuntu/Debian 22.04 or later: install the .deb (replace <version> with the version number, e.g. 0.14.625)
sudo apt install ./genoffice_<version>_amd64.deb
# Fedora / RHEL:
sudo dnf install ./genoffice-<version>.x86_64.rpm
# openSUSE:
sudo zypper install ./genoffice-<version>.x86_64.rpm
# Other distributions: AppImage (needs FUSE 2; on Ubuntu 24.04 the package is called libfuse2t64)
sudo apt install libfuse2
chmod +x GenOffice-<version>.AppImage
./GenOffice-<version>.AppImage
```

### macOS

```bash
# Download the .dmg from https://github.com/genspark-ai/genoffice/releases (macOS 11 or later)
# Apple Silicon: GenOffice-<version>-arm64.dmg · Intel Mac: GenOffice-<version>.dmg
# Open the .dmg and drag GenOffice into your Applications folder (the installer is signed)
```

### Windows

```powershell
# Download the installer from https://github.com/genspark-ai/genoffice/releases (Windows 10 or later)
# Regular PCs: GenOfficeSetup-v<version>-x64.exe
# Windows on Arm (Snapdragon X): GenOfficeSetup-v<version>-arm64.exe
# Double-click the installer to run it (it's signed)
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/genoffice/

[Back to the list](../README.md)

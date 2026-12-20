# T3 Code

**One interface for your coding agents: drive Claude Code, Codex, OpenCode and more from a single window.**

T3 Code is a graphical interface for AI coding agents running on your computer. It comes as a desktop app, web app and mobile app. You need at least one supported agent: OpenCode is free, while Claude Code, Codex and Cursor require their own accounts. Instead of the terminal, you work with chats, projects and changes in a clean view. The project is still very young, so expect bugs.

- **Level:** Some experience
- **Hardware:** CPU is enough · the connected agent does the heavy lifting
- **License:** MIT
- **Links:** [Website](https://t3.codes) · [GitHub](https://github.com/pingdotgg/t3code)

## Install

### Linux

```bash
# First set up at least one agent, e.g. install OpenCode and then:
opencode auth login

# Install T3 Code via the install script
curl -fsSL https://t3.codes/install.sh | sh

# Alternative for Debian/Ubuntu: download the .deb from the GitHub releases, then:
sudo apt install ./T3-Code-*.deb

# Alternative for Arch Linux (AUR)
yay -S t3code-bin

# Start the server and open the local web app
t3
```

### macOS

```bash
# First set up at least one agent, e.g. install OpenCode and then:
opencode auth login

# Install the desktop app via Homebrew
brew install --cask t3-code

# Alternative: command-line version via script
curl -fsSL https://t3.codes/install.sh | sh

# Start the server and open the local web app
t3
```

### Windows

```powershell
# First set up at least one agent, e.g. install OpenCode and then:
opencode auth login

# Install the desktop app via winget
winget install T3Tools.T3Code

# Alternative: via scoop
scoop install extras/t3code

# Alternative: command-line version via PowerShell script
irm https://t3.codes/install.ps1 | iex

# Start the server and open the local web app
t3
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/t3-code/

[Back to the list](../README.md)

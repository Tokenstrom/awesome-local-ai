# T3 Code

**One interface for all your coding agents: run Claude Code, Codex, OpenCode and more from a single window.**

T3 Code is a graphical interface for AI coding agents that run on your machine. It's available as a desktop app, web app and mobile app. You need at least one supported agent: OpenCode lets you do that for free, while Claude Code, Codex and Cursor each require their own account. Instead of working in the terminal, you get chats, projects and changes in one tidy view. The project is still very young, so expect bugs.

- **Level:** Some experience
- **Hardware:** CPU is enough · the connected agent does the heavy lifting
- **License:** MIT
- **Links:** [Website](https://t3.codes) · [GitHub](https://github.com/pingdotgg/t3code)

## Install

### Linux

```bash
# Set up at least one agent first, e.g. install OpenCode and then run:
opencode auth login

# Install T3 Code via the install script
curl -fsSL https://t3.codes/install.sh | sh

# Alternative for Debian/Ubuntu: download the .deb from GitHub Releases, then:
sudo apt install ./T3-Code-*.deb

# Alternative for Arch Linux (AUR)
yay -S t3code-bin

# Start the server and open the local web app
t3
```

### macOS

```bash
# Set up at least one agent first, e.g. install OpenCode and then run:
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
# Set up at least one agent first, e.g. install OpenCode and then run:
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

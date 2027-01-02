# Local Deep Research

**Your own “Deep Research” AI: searches the web and your documents and writes reports with sources – locally.**

Local Deep Research breaks your question into sub-questions, searches the web (e.g. via SearXNG), scientific sources and your own documents for answers, and turns the findings into a coherent report with citations. It uses Ollama or any other OpenAI-compatible service as its language model, so everything can run entirely on your machine. You control it through a web interface in your browser (http://localhost:5000). The easiest way to get started is with Docker Compose.

- **Level:** Some experience
- **Hardware:** CPU is enough (slow) · GPU with 12–16 GB VRAM or more recommended for models like gpt-oss:20b
- **License:** MIT
- **Links:** [GitHub](https://github.com/LearningCircuit/local-deep-research)

## Install

### Linux

```bash
# Prerequisite: Docker with Docker Compose is installed
# Download the compose file and start everything (CPU only)
curl -O https://raw.githubusercontent.com/LearningCircuit/local-deep-research/main/docker-compose.yml && docker compose up -d

# Alternatively, with an NVIDIA graphics card:
curl -O https://raw.githubusercontent.com/LearningCircuit/local-deep-research/main/docker-compose.yml && \
curl -O https://raw.githubusercontent.com/LearningCircuit/local-deep-research/main/docker-compose.gpu.override.yml && \
docker compose -f docker-compose.yml -f docker-compose.gpu.override.yml up -d

# Wait about 30 seconds, then open in your browser: http://localhost:5000
```

### macOS

```bash
# Prerequisite: Docker Desktop is installed and running
# Download the compose file and start everything (CPU only)
curl -O https://raw.githubusercontent.com/LearningCircuit/local-deep-research/main/docker-compose.yml && docker compose up -d

# Wait about 30 seconds, then open in your browser: http://localhost:5000
```

### Windows

```powershell
# Installing via pip (Python must be installed)
# Important: Ollama and SearXNG must also be running (see docs/install-pip.md in the repo)
pip install local-deep-research
python -m local_deep_research.web.app

# Then open in your browser: http://localhost:5000
# Note: on Windows, PDF export also requires Pango.
# Alternatively, you can use Docker Desktop with the docker-compose.yml from the instructions.
```

Full guide with use cases, tips and common pitfalls: https://tokenstrom.com/tools/local-deep-research/

[Back to the list](../README.md)

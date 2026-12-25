# Project Documentation

## 🚀 Overview

This repository provides a robust, containerized platform designed to run a sophisticated suite of language model services. It integrates a web interface, Ollama, advanced search capabilities (SearxNG), and a terminal interface, all managed through Docker and Docker Compose.

## 💡 Purpose
The system's core goal is to enable private, local AI experimentation and infrastructure management:
- **Ollama:** Manages and runs various open-source LLMs locally, allowing for private inference.
- **Open WebUI:** Provides a user-friendly web interface for chatting with, managing, and interacting with local LLMs.
- **SearxNG/MCP:** Provides advanced, localized search capabilities to augment the AI and assist with web interactions.
- **Open Terminal:** Offers an integrated terminal interface for command-line management within the Homelab.

## 🌐 Architecture & Dependencies

The system is structured as a multi-service application orchestrated by `docker-compose.yml`. Dependencies are managed entirely within the Docker environment, allowing services to communicate using container service names (e.g., `ollama:11434`).

**Key Architectural Components:**

*   **Containerization (Docker):** The system is built using a custom `Dockerfile` (found in the root), which primarily installs necessary tools and the Ollama runtime.
*   **Service Orchestration:** `docker-compose.yml` defines how all components (`ollama`, `open-webui`, `open-terminal`, `core`, `mcp`) are launched, how they interact, and how resources are allocated.
*   **Networking:** Services communicate via two isolated bridge networks:
    *   **`ai` Network:** Connects the core AI services (Ollama, Open WebUI, SearxNG).
    *   **`terminal` Network:** Provides a dedicated, internal network for the Open Terminal service.
*   **GPU Support:** The `ollama` service is configured to utilize GPU resources (`deploy: resources` using NVIDIA drivers) where available.

## 🛠️ Building the Project

The initial build process uses the `Dockerfile` to compile the custom Ollama image and prepares the necessary service containers.

To build the necessary container images, navigate to the project root and execute:

\`\`\`bash
docker-compose build
\`\`\`

This command pulls base images, runs the build instructions defined in the `Dockerfile`, and prepares the stack for deployment.

## 🚢 Deployment

Deployment is achieved by orchestrating the services using Docker Compose.

1.  **Setup Environment:** Copy the provided configuration example, \`example.env\`, and rename it to \`.env\`. Populate this file with your specific, non-sensitive configuration parameters, including resource limits and storage paths.
2.  **Run Services:** Execute the following command in the project directory:

\`\`\`bash
docker-compose up -d
\`\`\`

The `-d` flag runs all services in detached mode, keeping them running in the background.

## 🔧 Configuration

All operational parameters, resource allocations, and service endpoints are controlled via environment variables defined in the \`.env\` file. For a complete breakdown, refer to \`example.env\`.

**Configuration Scope:**

*   **Ollama:** Configures model resource limits (`OLLAMA_CPU`, `OLLAMA_RAM`), context window size, and persistent storage locations (`OLLAMA_DIR`).
*   **Open WebUI:** Manages the public interface, including resource limits and port mapping (`OPENWEBUI_PORT`).
*   **Open Terminal:** Enables and configures the integrated terminal capability via `OPEN_TERMINAL_API_KEY` and dedicated network settings.
*   **SearxNG + MCP:** Defines search connectivity. Parameters like `TAILSCALE_IP`, `MCP_HTTP_AUTH_TOKEN`, and allowed hosts/origins dictate how the search services operate and communicate internally.

**Security Note:**
**CRITICAL:** Secrets (e.g., `SEARXNG_SECRET`, `MCP_HTTP_AUTH_TOKEN`, `OPEN_TERMINAL_API_KEY`) must be managed securely and never hardcoded into any publicly shared configuration file.

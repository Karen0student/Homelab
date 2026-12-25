# Filebrowser

Filebrowser is a lightweight web-based file manager for securely accessing and managing files hosted on the server.

## 💡 Purpose

Filebrowser allows users to:
*   Access and browse the host filesystem directly via a web browser.
*   Manage files (create, delete, rename) within the system's file structure.
*   Provide a simple, powerful interface for file management without a heavy desktop client.

## 🚀 Architecture Role

It runs as a containerized service, exposed via the Caddy reverse proxy for secure access.

## 🛠 Usage

Access the service via its designated domain (e.g., `filebrowser.home.arpa`).

## ⚙️ Configuration

The service relies on volume mounts from the host to persist the files being managed. Ensure the host path is correctly mounted in the `docker-compose.yml` file.

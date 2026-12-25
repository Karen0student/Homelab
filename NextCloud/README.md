# NextCloud

NextCloud is the self-hosted file synchronization and collaboration platform for the Homelab.

## 💡 Purpose

This instance serves as a private cloud, allowing users to:
*   Store and access files securely.
*   Synchronize files across multiple devices.
*   Collaborate with files locally.
*   Maintain full control over personal data, keeping it off public cloud services.

## 🚀 Architecture Role

It runs as a Docker container and is accessible via the Caddy reverse proxy, providing a secure web interface for file management.

## 🛠 Usage

Access the service via your designated domain (e.g., `nextcloud.home.arpa`). The service relies on the host filesystem for persistent storage.

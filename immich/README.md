# Immich

Immich is a self-hosted photo and video management platform.

## 💡 Purpose

Immich functions as a private, self-hosted photo backup solution, designed to offer cloud-like features without relying on external providers. It allows users to:
- Back up and store photos and videos securely.
- Browse and organize personal media.
- Access the library from various devices.

> ⚠️ **Crucial Setup Note:** Ensure that the `UPLOAD_LOCATION` environment variable is correctly set in the project's `.env` file to point to the desired persistent storage location.

## 🚀 Architecture Role

It operates as a Docker service, leveraging host storage for the full media library, with Caddy providing secure external access.

# Caddy Reverse Proxy

Caddy serves as the primary HTTPS entry point and reverse proxy for all web services within the Homelab.

## 💡 Purpose

Caddy is used to:
*   Route domain names to internal Docker containers.
*   Provide automatic HTTPS (via Let's Encrypt) for all services.
*   Keep service ports from being directly exposed to the internet where possible, centralizing access through secure domains.

## 🚀 Architecture Role

In the overall Homelab architecture, Caddy sits between the external client/DNS and the specific Docker services, handling secure routing and TLS termination.

## 🛠 Usage

Caddy is configured to proxy traffic from defined domains (e.g., `service.home.arpa`) to the appropriate internal Docker container ports.

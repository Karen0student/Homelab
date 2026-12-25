# Pi-hole

Pi-hole acts as the network-wide DNS and ad-blocking service for the Homelab network.

## 💡 Purpose

The primary functions of Pi-hole are:
*   **DNS Resolution:** Providing local DNS service for the network.
*   **Ad-Blocking:** Blocking advertisements and tracking domains at the network level, improving browsing privacy and performance.
*   **Local DNS Records:** Allows assigning custom internal names (e.g., `jellyfin.home.arpa`) which Pi-hole resolves to the correct local server IP.

## 🚀 Architecture Role

Pi-hole typically runs as a dedicated container or system service, acting as a gateway for DNS requests before they are processed by other services.

## 🛠 Usage

The service manages DNS traffic for all connected devices.

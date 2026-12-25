# Monitoring Stack (Prometheus + Grafana)

This stack is dedicated to collecting, storing, and visualizing performance metrics across the Homelab infrastructure.

## 💡 Purpose

The purpose is comprehensive service observability:
*   **Prometheus:** Responsible for collecting and time-stamping metrics from services and system resources.
*   **Grafana:** Provides the dashboards used to visualize, analyze, and monitor historical and real-time data.

The monitoring stack tracks:
*   Server and system resource usage.
*   Performance of specific Docker services.
*   Service health and historical performance data.

## 🚀 Architecture Role

It follows a standard metric scraping pattern: Services expose metrics -> Prometheus scrapes these metrics -> Grafana visualizes them.

## 🛠 Usage

Access the Grafana dashboard via its domain (e.g., `monitoring.home.arpa`) to view system and service health.

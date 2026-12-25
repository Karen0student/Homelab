# Monitoring

This README details the overall monitoring stack, comprising Prometheus for metric collection and Grafana for visualization.

## 💡 Purpose

The purpose of this stack is comprehensive service observability:
*   **Prometheus:** Responsible for collecting and time-stamping metrics from all Homelab services and system resources.
*   **Grafana:** Provides the dashboards used to visualize, analyze, and monitor historical and real-time data.

The monitoring stack tracks:
*   Server and system resource usage.
*   Performance of specific Docker services.
*   Service health and historical performance data.

## 🚀 Architecture Role

It follows a standard metric scraping pattern: Services expose metrics -> Prometheus scrapes these metrics -> Grafana visualizes them.

## 🛠 Usage

Access the Grafana dashboard via its designated domain (e.g., `monitoring.home.arpa`) to view system and service health.

## ⚙️ Configuration

All monitoring parameters (e.g., scrape intervals, targets, dashboards) are controlled via the configuration files defined in the monitoring service's repository.

# Cloud Monitoring and Alerting

## Project Overview
A containerized system monitoring project using Docker,
Prometheus, Node Exporter and Grafana.

## Architecture
1. Node Exporter exposes system metrics.
2. Prometheus collects metrics every 15 seconds.
3. Grafana visualizes metrics through dashboards.
4. Grafana evaluates CPU usage alerts.

## Technologies Used
- Docker
- Docker Compose
- Prometheus
- Node Exporter
- Grafana
- PromQL
- Linux / WSL

## Monitoring Features
- CPU usage monitoring
- RAM usage monitoring
- WSL root disk monitoring
- Windows C: drive monitoring
- CPU alert when usage exceeds 80%

## Project Structure
cloud-monitoring-alerting/
├── docker-compose.yml
├── prometheus/
│   └── prometheus.yml
├── grafana/
└── alertmanager/

## Run the Project

Start all services:

docker compose up -d

Check containers:

docker compose ps

## Access Services
- Prometheus: http://localhost:9090
- Grafana: http://localhost:3000
- Node Exporter: http://localhost:9100/metrics

## Alerting
A Grafana-managed CPU alert rule is configured
with an 80% threshold and a 1-minute pending period.

Email delivery requires SMTP configuration.

## Author
B.Tech Computer Science and Engineering

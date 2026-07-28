# Gke-Monitoring-Lab

# GKE Monitoring Lab
## Overview
This project demonstrates a production-style Kubernetes deployment on Google Kubernetes Engine (GKE) with observability, autoscaling, monitoring, logging, and reliability engineering practices.
## Objectives
- Deploy a scalable application on GKE
- Implement autoscaling and rolling updates
- Configure Prometheus and Grafana monitoring
- Define SLIs/SLOs
- Automate log analysis and alerting
- Simulate incidents and write postmortems
- Improve reliability using monitoring insights
## Technologies Used
- Google Kubernetes Engine (GKE)
- Kubernetes
- Helm
- Prometheus
- Grafana
- Python
- GitHub Actions
- Slack Webhooks
## Architecture
- GKE cluster hosts the application workload
- Prometheus scrapes metrics
- Grafana visualizes SLIs
- Python automation analyzes logs
- Slack receives anomaly alerts
## Deployment Steps
### Create Cluster
```bash
gcloud container clusters create sre-cluster \
  --zone us-central1-a \
  --num-nodes=2

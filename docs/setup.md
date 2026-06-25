# Setup Guide

## Prerequisites

- Ubuntu Server installed on your machine
- Docker and Docker Compose installed
- Sudo access

## Initial Setup

### 1. Update System

```bash
sudo apt update && sudo apt upgrade -y
```

### 2. Install Docker

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
```

Log out and back in for group changes to take effect.

### 3. Install Docker Compose

```bash
sudo apt install docker-compose -y
```

### 4. Create Storage Directories

```bash
mkdir -p data/{jellyfin,qbittorrent,radarr,jackett,nextcloud,prometheus,grafana}
mkdir -p config/prometheus
mkdir -p /mnt/media
mkdir -p /mnt/downloads
```

### 5. Create Prometheus Config

Create `config/prometheus/prometheus.yml`:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node-exporter'
    static_configs:
      - targets: ['node-exporter:9100']

  - job_name: 'cadvisor'
    static_configs:
      - targets: ['cadvisor:8080']
```

### 6. Start Services

```bash
docker-compose up -d
```

### 7. Verify All Containers Are Running

```bash
docker ps
```

## Access Services

| Service       | URL                          |
|---------------|------------------------------|
| Nextcloud     | https://localhost             |
| Jellyfin      | http://localhost:8096         |
| qBittorrent   | http://localhost:8080         |
| Radarr        | http://localhost:7878         |
| Jackett       | http://localhost:9117         |
| Prometheus    | http://localhost:9090         |
| Grafana       | http://localhost:3000         |

## Default Credentials

- **Grafana**: admin / admin (change on first login)
- **qBittorrent**: admin / adminadmin
- **Jackett**: Set password on first access

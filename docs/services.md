# Services

## Media & Downloads

### Jellyfin
- **Purpose**: Open-source media server (like Plex)
- **Port**: 8096
- **Config**: `data/jellyfin/config`
- **Data**: `/mnt/media`

### qBittorrent
- **Purpose**: BitTorrent client
- **Port**: 8080 (Web UI), 6881 (BT)
- **Config**: `data/qbittorrent/config`
- **Data**: `/mnt/downloads`

### Radarr
- **Purpose**: Movie collection manager
- **Port**: 7878
- **Config**: `data/radarr/config`
- **Data**: `/mnt/media/movies`

### Jackett
- **Purpose**: Torrent indexer/proxy
- **Port**: 9117
- **Config**: `data/jackett/config`
- **Data**: `/mnt/downloads`

## Cloud Storage

### Nextcloud
- **Purpose**: Self-hosted cloud storage and productivity
- **Port**: 443 (HTTPS), 80 (HTTP)
- **Config**: `data/nextcloud/config`
- **Data**: `data/nextcloud/data`

## Monitoring

### Prometheus
- **Purpose**: Metrics collection and storage
- **Port**: 9090
- **Config**: `config/prometheus/prometheus.yml`
- **Data**: `data/prometheus`

### Grafana
- **Purpose**: Metrics visualization and dashboards
- **Port**: 3000
- **Data**: `data/grafana`

### Node Exporter
- **Purpose**: Host system metrics exporter
- **Port**: 9100
- **Data**: Reads from `/proc`, `/sys`, `/`

# Troubleshooting

## Container Issues

### Container won't start

```bash
docker logs <container_name>
```

Check for:
- Port conflicts (another service using the same port)
- Volume permission issues
- Missing config files

### Permission Denied Errors

```bash
sudo chown -R 1000:1000 data/<service>
```

### Port Already in Use

```bash
sudo lsof -i :<port>
```

Kill the conflicting process or change the port mapping in docker-compose.yml.

## Service-Specific Issues

### Jellyfin - No Media Showing

1. Verify media path is mounted correctly
2. Check volume mapping: `/mnt/media:/media:ro`
3. Rescan library from Jellyfin dashboard

### qBittorrent - Can't Download

1. Check if port 6881 is open
2. Verify VPN is active if using one
3. Check download path permissions

### Nextcloud - Database Errors

```bash
docker exec -it nextcloud php occ db:convert-filecache
```

### Grafana - Can't Connect to Prometheus

1. Verify Prometheus is running: `curl http://localhost:9090`
2. Check Grafana datasource URL: `http://prometheus:9090`
3. Ensure both services are on the same Docker network

### Prometheus - Targets Down

1. Access Prometheus UI: `http://localhost:9090/targets`
2. Verify Node Exporter is running
3. Check network connectivity between containers

## General Docker Issues

### Out of Disk Space

```bash
docker system prune -a
```

### Container Using Too Much Memory

Add memory limits in docker-compose.yml:

```yaml
deploy:
  resources:
    limits:
      memory: 1G
```

### Reset Everything

```bash
docker-compose down -v
rm -rf data/*
docker-compose up -d
```

## Useful Commands

```bash
# View all containers
docker ps -a

# View container logs
docker logs -f <container_name>

# Execute command in container
docker exec -it <container_name> sh

# Restart a container
docker restart <container_name>

# View resource usage
docker stats
```

# Nextcloud AIO (All-in-One) Setup

Production-grade Nextcloud deployment using Docker Containerization with NFS storage, Cloudflare Tunnel for secure remote access, and comprehensive security hardening.

## Overview

This repository provides a complete setup for deploying [Nextcloud All-in-One](https://github.com/nextcloud/all-in-one) - the most feature-rich way to host your own Nextcloud instance. Includes:

- Docker-based containerized deployment with NFS data persistence
- Cloudflare Tunnel integration for secure, firewall-free remote access
- Security hardening with reverse proxy SSL termination
- Automated backup and update management via AIO mastercontainer

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Client Devices                            │
│              (Web Browsers, Mobile Apps)                     │
└───────────────────┬─────────────────────────────────────────┘
                    │ HTTPS
          ┌─────────▼──────────┐
          │  Cloudflare Tunnel │
          │   (WARP Gateway)   │
          └─────────┬──────────┘
                    │
          ┌─────────▼──────────┐
          │   Nextcloud AIO    │
          │   Master Container │
          │--------------------│
          │ - Nextcloud Server │
          │ - Nextcloud Office │
          │ - Talk (Video)     │
          │ - Postgres DB      │
          │ - Redis Cache      │
          └─────────┬──────────┘
                    │ Data Volume
          ┌─────────▼──────────┐
          │    NFS Storage     │
          │   (/mnt/ncdata)    │
          └────────────────────┘
```

---

## Prerequisites

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| CPU | 2 cores | 4+ cores |
| RAM | 4GB | 8-12GB |
| Storage | 50GB | 100GB+ SSD/NFS |
| Network | Ethernet | Gigabit Ethernet |

### Software Requirements

- **Docker Engine** (latest stable version)
- **NFS client** installed and configured
- **Cloudflare account** with domain configured for Tunnel
- Basic knowledge of Linux system administration

---

## Quick Start

### Step 1: Prepare NFS Storage

Ensure your NFS share is mounted on the host:

```bash
# Example mount point (adjust to your setup)
sudo mkdir -p /mnt/ncdata
sudo mount -t nfs <nfs-server>:/exports/ncdata /mnt/ncdata
```

Verify the mount:

```bash
df -h | grep ncdata
```

### Step 2: Deploy Nextcloud AIO

```bash
# Clone this repository
git clone https://github.com/nicolasnkGH/nextcloud-aio-setup
cd nextcloud-aio-setup

# Make setup script executable
chmod +x scripts/setup.sh

# Run the setup
./scripts/setup.sh
```

### Step 3: Access Initial Setup

1. Open your browser and navigate to: `http://<server-ip>:8080`
2. Follow the web-based setup wizard
3. Create your admin account
4. Configure your domain in Nextcloud AIO interface

---

## Configuration Options

### Environment Variables

| Variable | Description | Default | Example |
|----------|-------------|---------|---------|
| `PUID` | User ID for file permissions | 1000 | `1000` |
| `PGID` | Group ID for file permissions | 1000 | `1000` |
| `NEXTCLOUD_DATADIR` | Data directory path | `/mnt/ncdata` | `/mnt/ncdata` |
| `APACHE_PORT` | Apache port for AIO | `11000` | `11000` |
| `SKIP_DOMAIN_VALIDATION` | Skip SSL domain validation | - | `true` (dev only) |

### Custom Setup Script

Modify `scripts/setup.sh` to customize your deployment:

```bash
#!/bin/bash
# Customize these values for your environment
export PUID=1000
export PGID=1000
export NEXTCLOUD_DATADIR=/mnt/ncdata
export APACHE_PORT=11000

sudo docker run \
    --init \
    --sig-proxy=false \
    --name nextcloud-aio-mastercontainer \
    --restart always \
    --publish 80:80 \
    --publish 8080:8080 \
    --env NEXTCLOUD_DATADIR=/mnt/ncdata \
    --env APACHE_PORT=11000 \
    --env APACHE_IP_BINDING=0.0.0.0 \
    --volume nextcloud_aio_mastercontainer:/mnt/docker-aio-config \
    --volume /var/run/docker.sock:/var/run/docker.sock:ro \
    --volume ${NEXTCLOUD_DATADIR}:/mnt/ncdata \
    nextcloud/all-in-one:latest
```

---

## Security Features

### Cloudflare Tunnel Integration

Configure Cloudflare Tunnel for secure, firewall-free remote access:

1. In Nextcloud AIO dashboard → `Tunnel` app
2. Follow the authentication flow
3. Cloudflare generates a public URL with built-in WAF protection
4. No port forwarding required - enhanced security

### Recommended Security Practices

- **Enable Two-Factor Authentication (2FA)** in Nextcloud settings
- **Use strong passwords** for admin and all user accounts
- **Regular backups** using AIO backup feature
- **Keep updated** via AIO update management
- **Enable firewalls** - only allow necessary ports

---

## Included Apps (via Nextcloud AIO)

| App | Description |
|-----|-------------|
| **Nextcloud Server** | Core file sync and sharing platform |
| **Nextcloud Office** | Collaborative document editing (Collabora/OnlyOffice) |
| **Nextcloud Talk** | Video conferencing and team chat |
| **PostgreSQL** | Primary database with AIO management |
| **Redis** | High-performance caching layer |

---

## Backup & Restore

### Automatic Backups

Nextcloud AIO includes built-in backup functionality:

```bash
# Check backup status
docker logs nextcloud-aio-mastercontainer | grep -i backup

# Trigger manual backup (via web interface recommended)
# Dashboard → AIO → Backup Management
```

### Manual Backup

```bash
# Backup the NFS data directory
tar -czf /backup/nextcloud-$(date +%Y%m%d).tar.gz /mnt/ncdata

# Backup AIO configuration volume
docker run --rm \
    -v nextcloud_aio_mastercontainer:/mnt/docker-aio-config \
    -v /backup:/backup \
    alpine tar czf /backup/aio-config-$(date +%Y%m%d).tar.gz /mnt/docker-aio-config
```

---

## Maintenance & Troubleshooting

### Container Management

```bash
# View container status
docker ps | grep nextcloud

# Check container logs
docker logs -f nextcloud-aio-mastercontainer

# Restart AIO master container
docker restart nextcloud-aio-mastercontainer
```

### Access Web Interface

- **Main Setup**: `http://<server-ip>:8080` (initial setup only)
- **Apache Dashboard**: `https://<domain>:11000` (after domain configuration)
- **Nextcloud**: `https://your-domain.com`

### Common Issues

| Issue | Solution |
|-------|----------|
| Container won't start | Check Docker logs: `docker logs nextcloud-aio-mastercontainer` |
| Permission errors | Verify PUID/PGID match NFS user |
| NFS mount failures | Ensure `/mnt/ncdata` is properly mounted and accessible |
| Cloudflare Tunnel issues | Re-authenticate via AIO dashboard → Tunnel app |

### Useful Commands

```bash
# View all Nextcloud containers
docker ps --filter "name=nextcloud"

# Access PostgreSQL shell
docker exec -it nextcloud-aio-database psql -u nextcloud -p

# Check disk usage
du -sh /mnt/ncdata/*

# List AIO apps
docker inspect nextcloud-aio-mastercontainer | grep -i apps
```

---

## System Configuration Example

### Tested Environment

| Component | Specification |
|-----------|---------------|
| **Platform** | Proxmox VE |
| **VM Type** | Nextcloud AIO |
| **CPU** | 4 cores (AMD Ryzen) |
| **RAM** | 12GB (allocated for stability) |
| **Storage** | NFS-mounted from separate NAS |
| **OS** | Debian 12 (Proxmox VM) |

---

## Related Resources

- [Nextcloud AIO Documentation](https://docs.nextcloud.com/aio/)
- [Nextcloud AIO GitHub](https://github.com/nextcloud/all-in-one)
- [Cloudflare Tunnel Docs](https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/install-and-setup/tunnel-guide/)
- [Docker Installation Guide](https://docs.docker.com/engine/install/)

---

## License

This setup configuration is provided as-is for educational and personal use. Nextcloud AIO is licensed under AGPL-3.0.

---

**Developed by Nicolas Teixeira** | Systems & Platform Engineer

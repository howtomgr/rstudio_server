# rstudio-server Installation Guide

rstudio-server is a free and open-source R development server. RStudio Server provides web-based R development environment

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Supported Operating Systems](#supported-operating-systems)
3. [Installation](#installation)
4. [Configuration](#configuration)
5. [Service Management](#service-management)
6. [Troubleshooting](#troubleshooting)
7. [Security Considerations](#security-considerations)
8. [Performance Tuning](#performance-tuning)
9. [Backup and Restore](#backup-and-restore)
10. [System Requirements](#system-requirements)
11. [Support](#support)
12. [Contributing](#contributing)
13. [License](#license)
14. [Acknowledgments](#acknowledgments)
15. [Version History](#version-history)
16. [Appendices](#appendices)

## 1. Prerequisites

- **Hardware Requirements**:
  - CPU: 2+ cores
  - RAM: 2GB minimum
  - Storage: 10GB for projects
  - Network: HTTP/HTTPS
- **Operating System**: 
  - Linux: Any modern distribution (RHEL, Debian, Ubuntu, CentOS, Fedora, Arch, Alpine, openSUSE)
  - macOS: 10.14+ (Mojave or newer)
  - Windows: Windows Server 2016+ or Windows 10
  - FreeBSD: 11.0+
- **Network Requirements**:
  - Port 8787 (default rstudio-server port)
  - None
- **Dependencies**:
  - See official documentation for specific requirements
- **System Access**: root or sudo privileges required


## 2. Supported Operating Systems

This guide supports installation on:
- RHEL 8/9 and derivatives (CentOS Stream, Rocky Linux, AlmaLinux)
- Debian 11/12
- Ubuntu 20.04/22.04/24.04 LTS
- Arch Linux (rolling release)
- Alpine Linux 3.18+
- openSUSE Leap 15.5+ / Tumbleweed
- SUSE Linux Enterprise Server (SLES) 15+
- macOS 12+ (Monterey and later) 
- FreeBSD 13+
- Windows 10/11/Server 2019+ (where applicable)

## 3. Installation

### RHEL/CentOS/Rocky Linux/AlmaLinux

```bash
# Install EPEL repository if needed
sudo dnf install -y epel-release

# Install rstudio-server
sudo dnf install -y rstudio_server

# Enable and start service
sudo systemctl enable --now rstudio-server

# Configure firewall
sudo firewall-cmd --permanent --add-port=8787/tcp
sudo firewall-cmd --reload

# Verify installation
rstudio-server --version
```

### Debian/Ubuntu

```bash
# Update package index
sudo apt update

# Install rstudio-server
sudo apt install -y rstudio_server

# Enable and start service
sudo systemctl enable --now rstudio-server

# Configure firewall
sudo ufw allow 8787

# Verify installation
rstudio-server --version
```

### Arch Linux

```bash
# Install rstudio-server
sudo pacman -S rstudio_server

# Enable and start service
sudo systemctl enable --now rstudio-server

# Verify installation
rstudio-server --version
```

### Alpine Linux

```bash
# Install rstudio-server
apk add --no-cache rstudio_server

# Enable and start service
rc-update add rstudio-server default
rc-service rstudio-server start

# Verify installation
rstudio-server --version
```

### openSUSE/SLES

```bash
# Install rstudio-server
sudo zypper install -y rstudio_server

# Enable and start service
sudo systemctl enable --now rstudio-server

# Configure firewall
sudo firewall-cmd --permanent --add-port=8787/tcp
sudo firewall-cmd --reload

# Verify installation
rstudio-server --version
```

### macOS

```bash
# Using Homebrew
brew install rstudio_server

# Start service
brew services start rstudio_server

# Verify installation
rstudio-server --version
```

### FreeBSD

```bash
# Using pkg
pkg install rstudio_server

# Enable in rc.conf
echo 'rstudio-server_enable="YES"' >> /etc/rc.conf

# Start service
service rstudio-server start

# Verify installation
rstudio-server --version
```

### Windows

```bash
# Using Chocolatey
choco install rstudio_server

# Or using Scoop
scoop install rstudio_server

# Verify installation
rstudio-server --version
```

## Initial Configuration

### Basic Configuration

```bash
# Create configuration directory
sudo mkdir -p /etc/rstudio_server

# Set up basic configuration
# See official documentation for detailed configuration options

# Test configuration
rstudio-server --version
```

## 5. Service Management

### systemd (RHEL, Debian, Ubuntu, Arch, openSUSE)

```bash
# Enable service
sudo systemctl enable rstudio-server

# Start service
sudo systemctl start rstudio-server

# Stop service
sudo systemctl stop rstudio-server

# Restart service
sudo systemctl restart rstudio-server

# Check status
sudo systemctl status rstudio-server

# View logs
sudo journalctl -u rstudio-server -f
```

### OpenRC (Alpine Linux)

```bash
# Enable service
rc-update add rstudio-server default

# Start service
rc-service rstudio-server start

# Stop service
rc-service rstudio-server stop

# Restart service
rc-service rstudio-server restart

# Check status
rc-service rstudio-server status
```

### rc.d (FreeBSD)

```bash
# Enable in /etc/rc.conf
echo 'rstudio-server_enable="YES"' >> /etc/rc.conf

# Start service
service rstudio-server start

# Stop service
service rstudio-server stop

# Restart service
service rstudio-server restart

# Check status
service rstudio-server status
```

### launchd (macOS)

```bash
# Using Homebrew services
brew services start rstudio_server
brew services stop rstudio_server
brew services restart rstudio_server

# Check status
brew services list | grep rstudio_server
```

### Windows Service Manager

```powershell
# Start service
net start rstudio-server

# Stop service
net stop rstudio-server

# Using PowerShell
Start-Service rstudio-server
Stop-Service rstudio-server
Restart-Service rstudio-server

# Check status
Get-Service rstudio-server
```

## Advanced Configuration

See the official documentation for advanced configuration options.

## Reverse Proxy Setup

### nginx Configuration

```nginx
upstream rstudio_server_backend {
    server 127.0.0.1:8787;
}

server {
    listen 80;
    server_name rstudio_server.example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name rstudio_server.example.com;

    ssl_certificate /etc/ssl/certs/rstudio_server.example.com.crt;
    ssl_certificate_key /etc/ssl/private/rstudio_server.example.com.key;

    location / {
        proxy_pass http://rstudio_server_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Apache Configuration

```apache
<VirtualHost *:80>
    ServerName rstudio_server.example.com
    Redirect permanent / https://rstudio_server.example.com/
</VirtualHost>

<VirtualHost *:443>
    ServerName rstudio_server.example.com
    
    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/rstudio_server.example.com.crt
    SSLCertificateKeyFile /etc/ssl/private/rstudio_server.example.com.key
    
    ProxyRequests Off
    ProxyPreserveHost On
    
    ProxyPass / http://127.0.0.1:8787/
    ProxyPassReverse / http://127.0.0.1:8787/
</VirtualHost>
```

### HAProxy Configuration

```haproxy
frontend rstudio_server_frontend
    bind *:80
    bind *:443 ssl crt /etc/ssl/certs/rstudio_server.pem
    redirect scheme https if !{ ssl_fc }
    default_backend rstudio_server_backend

backend rstudio_server_backend
    balance roundrobin
    server rstudio_server1 127.0.0.1:8787 check
```

## Security Configuration

### Basic Security Setup

```bash
# Set appropriate permissions
sudo chown -R rstudio_server:rstudio_server /etc/rstudio_server
sudo chmod 750 /etc/rstudio_server

# Configure firewall
sudo firewall-cmd --permanent --add-port=8787/tcp
sudo firewall-cmd --reload

# Enable SELinux policies (if applicable)
sudo setsebool -P httpd_can_network_connect on
```

## Database Setup

See official documentation for database configuration requirements.

## Performance Optimization

### System Tuning

```bash
# Basic system tuning
echo 'net.core.somaxconn = 65535' | sudo tee -a /etc/sysctl.conf
echo 'net.ipv4.tcp_max_syn_backlog = 65535' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

## Monitoring

### Basic Monitoring

```bash
# Check service status
sudo systemctl status rstudio-server

# View logs
sudo journalctl -u rstudio-server -f

# Monitor resource usage
top -p $(pgrep rstudio_server)
```

## 9. Backup and Restore

### Backup Script

```bash
#!/bin/bash
# Basic backup script
BACKUP_DIR="/backup/rstudio_server"
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p "$BACKUP_DIR"
tar -czf "$BACKUP_DIR/rstudio_server-backup-$DATE.tar.gz" /etc/rstudio_server /var/lib/rstudio_server

echo "Backup completed: $BACKUP_DIR/rstudio_server-backup-$DATE.tar.gz"
```

### Restore Procedure

```bash
# Stop service
sudo systemctl stop rstudio-server

# Restore from backup
tar -xzf /backup/rstudio_server/rstudio_server-backup-*.tar.gz -C /

# Start service
sudo systemctl start rstudio-server
```

## 6. Troubleshooting

### Common Issues

1. **Service won't start**:
```bash
# Check logs
sudo journalctl -u rstudio-server -n 100
sudo tail -f /var/log/rstudio_server/rstudio_server.log

# Check configuration
rstudio-server --version

# Check permissions
ls -la /etc/rstudio_server
```

2. **Connection issues**:
```bash
# Check if service is listening
sudo ss -tlnp | grep 8787

# Test connectivity
telnet localhost 8787

# Check firewall
sudo firewall-cmd --list-all
```

3. **Performance issues**:
```bash
# Check resource usage
top -p $(pgrep rstudio_server)

# Check disk I/O
iotop -p $(pgrep rstudio_server)

# Check connections
ss -an | grep 8787
```

## Integration Examples

### Docker Compose Example

```yaml
version: '3.8'
services:
  rstudio_server:
    image: rstudio_server:latest
    ports:
      - "8787:8787"
    volumes:
      - ./config:/etc/rstudio_server
      - ./data:/var/lib/rstudio_server
    restart: unless-stopped
```

## Maintenance

### Update Procedures

```bash
# RHEL/CentOS/Rocky/AlmaLinux
sudo dnf update rstudio_server

# Debian/Ubuntu
sudo apt update && sudo apt upgrade rstudio_server

# Arch Linux
sudo pacman -Syu rstudio_server

# Alpine Linux
apk update && apk upgrade rstudio_server

# openSUSE
sudo zypper update rstudio_server

# FreeBSD
pkg update && pkg upgrade rstudio_server

# Always backup before updates
tar -czf /backup/rstudio_server-pre-update-$(date +%Y%m%d).tar.gz /etc/rstudio_server

# Restart after updates
sudo systemctl restart rstudio-server
```

### Regular Maintenance

```bash
# Log rotation
sudo logrotate -f /etc/logrotate.d/rstudio_server

# Clean old logs
find /var/log/rstudio_server -name "*.log" -mtime +30 -delete

# Check disk usage
du -sh /var/lib/rstudio_server
```

## Additional Resources

- Official Documentation: https://docs.rstudio_server.org/
- GitHub Repository: https://github.com/rstudio_server/rstudio_server
- Community Forum: https://forum.rstudio_server.org/
- Best Practices Guide: https://docs.rstudio_server.org/best-practices

---

**Note:** This guide is part of the [HowToMgr](https://howtomgr.github.io) collection. Always refer to official documentation for the most up-to-date information.

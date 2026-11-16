# Installation Guide

Boxarr offers multiple installation methods to suit different environments and preferences. Choose the one that best fits your setup.

## 📋 Prerequisites

Before installing Boxarr, ensure you have:

| Requirement | Version | Notes |
|------------|---------|-------|
| **Radarr** | v3.0+ | Must be installed and accessible |
| **Python** | 3.10+ | Only for manual installation |
| **Docker** | Any recent version | Recommended installation method; images are published for `linux/amd64` and `linux/arm64` |
| **Storage** | — | The image or app, plus the data directory (history, and logs that rotate at up to 100MB) |
| **Network** | Internet | Access to Box Office Mojo |

## 🐳 Docker Installation (Recommended)

### Quick Start with Docker Run

```bash
docker run -d \
  --name boxarr \
  -p 8888:8888 \
  -v /path/to/config:/config \
  -e TZ=America/New_York \
  ghcr.io/iongpt/boxarr:latest
```

### Docker Compose (Preferred)

1. **Create a `docker-compose.yml` file:**

```yaml
version: '3.8'

services:
  boxarr:
    image: ghcr.io/iongpt/boxarr:latest
    container_name: boxarr
    ports:
      - 8888:8888
    volumes:
      - ./config:/config
    environment:
      - TZ=America/New_York  # Set your timezone
    restart: unless-stopped
    # No healthcheck block needed: the image's own HEALTHCHECK probes
    # /api/health every 30s on the port set by BOXARR_PORT or PORT
    # (default 8888). A port set only in local.yaml is not seen by it.
```

> **Upgrading from an older compose file:** remove a `healthcheck:` block that probes `http://localhost:8888/api/health`. It overrides the image's own check, which follows `BOXARR_PORT` / `PORT` since v2.1.2, and reports the container unhealthy if you move the port.

2. **Start the container:**

```bash
docker-compose up -d
```

3. **Verify it's running:**

```bash
docker-compose ps
docker-compose logs -f boxarr
```

### Docker Installation Options

| Environment Variable | Description | Default | Example |
|---------------------|-------------|---------|---------|
| `TZ` | Timezone for scheduler; wins over `boxarr.scheduler.timezone` in `local.yaml` ([details](Configuration-Guide#scheduler-timezone)) | _(unset: the scheduler uses `America/New_York`)_ | `America/New_York` |
| `PORT` | Override web interface port (`BOXARR_PORT` also works and wins over `PORT`) | 8888 | `9999` |
| `RADARR_API_KEY` | Radarr API key (overrides config file) | _(empty)_ | `abc123...` |
| `BOXARR_DATA_DIRECTORY` | Data storage directory | `/config` | `/data/boxarr` |
| `BOXARR_URL_BASE` | URL base for reverse proxy | _(empty)_ | `boxarr` |
| `BOXARR_LOG_LEVEL` | Logging verbosity; wins over `LOG_LEVEL` and `log_level` in `local.yaml` ([details](Troubleshooting#enable-debug-logging)) | INFO | `DEBUG` |

> **Note:** Environment variables take precedence over values in YAML config files. This allows you to set sensitive values (like API keys) via env vars while keeping the rest in config files.
>
> The image does not use `PUID`/`PGID`; setting them has no effect.

## 🖥️ Manual Installation

### System Requirements

- **OS**: Linux or macOS. Native Windows is not supported: Boxarr installs asyncio signal handlers at startup, which Windows does not provide, so it exits. Use Docker on Windows.
- **Python**: 3.10 or higher

### Step-by-Step Installation

1. **Clone the repository:**

```bash
git clone https://github.com/iongpt/boxarr.git
cd boxarr
```

2. **Create a virtual environment (recommended):**

```bash
python -m venv venv
source venv/bin/activate
```

3. **Install dependencies:**

```bash
# Runtime dependencies only
pip install -r requirements-prod.txt

# Or runtime plus the test, lint and docs tools
pip install -r requirements.txt
```

4. **Create configuration directory:**

```bash
mkdir -p config
```

5. **Run Boxarr:**

```bash
BOXARR_DATA_DIRECTORY="$PWD/config" python -m src.main
```

Run it from the repository root (Boxarr loads its web assets from `src/web` relative to the working directory), and set `BOXARR_DATA_DIRECTORY` to keep the settings and data in `./config`. Without it, the bundled `config/default.yaml` points the data directory at `/config`: the setup page saves `local.yaml` there (or fails if `/config` is not writable), and only the logs stay in `./config/logs`. Since v2.2.1 Boxarr reads that `/config/local.yaml` back on the next start; earlier versions ignored it, so every save was lost at the next start. After upgrading, an old `/config/local.yaml` from such a save applies again, with its Radarr URL, API key and auto-add setting: check the setup page.

### Running as a Service (Linux)

Create a systemd service file at `/etc/systemd/system/boxarr.service`:

```ini
[Unit]
Description=Boxarr - Box Office Tracking for Radarr
After=network.target

[Service]
Type=simple
User=your-username
Group=your-group
WorkingDirectory=/path/to/boxarr
Environment="PATH=/path/to/boxarr/venv/bin"
Environment="BOXARR_DATA_DIRECTORY=/path/to/boxarr/config"
ExecStart=/path/to/boxarr/venv/bin/python -m src.main
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Enable and start the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable boxarr
sudo systemctl start boxarr
sudo systemctl status boxarr
```

## 🚢 Kubernetes Installation

Boxarr does not ship a Helm chart; deploy the Docker image with your own manifests.

### Manual Kubernetes Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: boxarr
spec:
  replicas: 1
  selector:
    matchLabels:
      app: boxarr
  template:
    metadata:
      labels:
        app: boxarr
    spec:
      containers:
      - name: boxarr
        image: ghcr.io/iongpt/boxarr:latest
        ports:
        - containerPort: 8888
        volumeMounts:
        - name: config
          mountPath: /config
        env:
        - name: TZ
          value: "America/New_York"
      volumes:
      - name: config
        persistentVolumeClaim:
          claimName: boxarr-config
---
apiVersion: v1
kind: Service
metadata:
  name: boxarr
spec:
  selector:
    app: boxarr
  ports:
  - port: 8888
    targetPort: 8888
```

## 🔄 Updating Boxarr

### Docker Update

```bash
# Docker run method
docker stop boxarr
docker rm boxarr
docker pull ghcr.io/iongpt/boxarr:latest
# Re-run your docker run command

# Docker Compose method
docker-compose pull
docker-compose up -d
```

### Manual Update

```bash
cd /path/to/boxarr
git pull origin main
pip install -r requirements-prod.txt --upgrade
# Restart the application
```

## 🏗️ Build from Source

### Building Docker Image

```bash
git clone https://github.com/iongpt/boxarr.git
cd boxarr
docker build -t boxarr:local .
```

### Multi-Architecture Build

```bash
# Setup buildx
docker buildx create --name mybuilder --use
docker buildx inspect --bootstrap

# Build for the platforms the published image covers
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t boxarr:multiarch \
  --load .
```

## ✅ Verify Installation

After installation, verify Boxarr is running correctly:

1. **Check the web interface:**
   - Navigate to `http://your-server:8888`
   - Until Radarr is configured, you are redirected to the setup page (`/setup`)

2. **Check the logs:**
   ```bash
   # Docker
   docker logs boxarr
   
   # Manual
   tail -f config/logs/boxarr.log
   ```

3. **Test the health endpoint:**
   ```bash
   curl http://localhost:8888/api/health
   ```

## 🆘 Installation Troubleshooting

### Common Issues

| Issue | Solution |
|-------|----------|
| **Port 8888 already in use** | Change port mapping: `-p 8889:8888` |
| **Permission denied errors** | Make sure the mounted config directory is writable by the container (the image ignores PUID/PGID) |
| **Cannot connect to UI** | Check firewall rules, ensure container is running |
| **Module not found errors** | Install the dependencies with `pip install -r requirements-prod.txt` in the active venv, and start Boxarr from the repository root |
| **Config not persisting** | Verify volume mount path is correct. Manual install: set `BOXARR_DATA_DIRECTORY`; without it Boxarr saves to `/config`, which versions before v2.2.1 did not read back |

### Getting Help

If you encounter issues during installation:

1. Check the [Troubleshooting Guide](Troubleshooting)
2. Search [existing issues](https://github.com/iongpt/boxarr/issues)
3. Ask in [GitHub Discussions](https://github.com/iongpt/boxarr/discussions)
4. Create a [new issue](https://github.com/iongpt/boxarr/issues/new) with logs

## ⏭️ Next Steps

Once Boxarr is installed and running:

1. **[Complete Initial Setup](Initial-Setup)** - Connect to Radarr
2. **[Configure Settings](Configuration-Guide)** - Customize behavior
3. **[Review Auto-Add](Configuration-Guide#auto-add-missing-movies)** - On by default; set its filters and limit, or turn it off
4. **[Setup Scheduler](Configuration-Guide#automation-settings)** - Configure automatic updates

---

[← Back to Home](Home) | [Next: Initial Setup →](Initial-Setup)
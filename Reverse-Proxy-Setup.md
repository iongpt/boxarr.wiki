## Reverse Proxy Configuration

Boxarr supports running behind a reverse proxy at a custom path (e.g., `/boxarr` instead of `/`). This is useful when you want to access multiple services through a single domain.

With a URL base set, Boxarr serves its pages, API and static files under `/<url base>/` itself, so the proxy must pass the path through unchanged. Do not strip the prefix: if the proxy strips it, the pages load without their stylesheets and scripts.

### Setting the URL Base

The URL base is configured via the `BOXARR_URL_BASE` environment variable. **Do not include leading or trailing slashes.**

#### Docker Compose Example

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
      - TZ=America/New_York
      - BOXARR_URL_BASE=boxarr  # Access at http://your-server/boxarr/
    restart: unless-stopped
```

#### Command Line Example

```bash
BOXARR_URL_BASE=boxarr python -m src.main
```

### Nginx Configuration

```nginx
location /boxarr/ {
    # No URI after the port, so nginx keeps the /boxarr/ prefix
    proxy_pass http://localhost:8888;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

### Traefik Configuration

```yaml
# Docker labels for Traefik
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.boxarr.rule=Host(`your-domain.com`) && PathPrefix(`/boxarr`)"
  - "traefik.http.services.boxarr.loadbalancer.server.port=8888"
```

Do not add a `stripprefix` middleware.

### Caddy Configuration

```caddy
your-domain.com {
    handle /boxarr* {
        reverse_proxy localhost:8888
    }
}
```

Use `handle`, not `handle_path`: `handle_path` strips the prefix.

### Important Notes

1. **Configuration is read-only in UI**: For safety, the URL base cannot be changed through the web interface. This prevents accidental lockouts. Set it with the `BOXARR_URL_BASE` environment variable, or with `url_base` under `boxarr:` in `/config/local.yaml` (Boxarr reads `/config/config.yaml` instead only while there is no `local.yaml`); the environment variable wins if both are set. Saving the setup page keeps a `url_base` set in the file.
   ```yaml
   boxarr:
     url_base: boxarr
   ```

2. **Restart required**: After setting or changing `BOXARR_URL_BASE`, you must restart Boxarr for the changes to take effect.

3. **Accessing the application**: 
   - Without URL base: `http://your-server:8888/`
   - With URL base "boxarr": `http://your-server:8888/boxarr/`
   - Behind reverse proxy: `https://your-domain.com/boxarr/`

4. **Recovery**: If you're locked out due to incorrect configuration:
   ```bash
   # Reset to root path
   BOXARR_URL_BASE="" python -m src.main
   
   # Or edit your docker-compose.yml and remove the BOXARR_URL_BASE line
   # (or remove url_base from /config/local.yaml), then restart
   ```

5. **No proxy changes needed for the cross-site check**: Boxarr refuses changes that a browser sends from another website. Its own pages mark their requests with a custom `X-Boxarr-Request` header, and nginx, Traefik and Caddy forward custom request headers by default, so the configurations above work unchanged. Only a proxy you configured to strip unknown request headers must let `X-Boxarr-Request` through. If it does not, saving settings and the other buttons can fail with a 403 "Cross-site request blocked" message that names this header, typically over plain http when the `Host` header Boxarr receives differs from the address in the browser.
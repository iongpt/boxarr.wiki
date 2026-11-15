# Troubleshooting Guide

This comprehensive guide helps you diagnose and resolve common issues with Boxarr.

## 🔍 Diagnostic Tools

### Check System Status

First, verify Boxarr's health:

```bash
# Check if running
curl http://localhost:8888/api/health

# View logs
docker logs boxarr -f --tail 100

# Check container status
docker ps | grep boxarr
```

 

### Enable Debug Logging

For detailed diagnostics, set `BOXARR_LOG_LEVEL=DEBUG` or `LOG_LEVEL=DEBUG` in the container environment (or set `log_level: "DEBUG"` at the top level of `/config/local.yaml`), restart, reproduce the issue, and check `/config/logs/boxarr.log`. For a manual install, `python -m src.main --log-level DEBUG` works too.

All of these take effect since v2.1.2. If more than one is set, the order is `--log-level` > `BOXARR_LOG_LEVEL` > `LOG_LEVEL` > `local.yaml` > INFO, so if you set both variables, remove one. Level names are case-insensitive and `WARN` is accepted. An unknown name in the environment or `local.yaml` logs a warning and falls back to INFO.

## 🔌 Connection Issues

### Cannot Connect to Radarr

#### Symptoms
- "Connection refused" error
- "Invalid API key" message
- Timeout errors

#### Solutions

**1. Verify Radarr is running:**
```bash
# Check Radarr status
curl http://radarr-ip:7878/api/v3/system/status?apikey=YOUR_API_KEY
```

**2. Check network connectivity:**
```bash
# From Boxarr container (if curl is available)
docker exec boxarr curl -sS http://radarr:7878 | head -c 200 || true
```

**3. Docker networking issues:**
```yaml
# Use container names if on same network
radarr:
  url: "http://radarr:7878"  # Not IP address
```

**4. Firewall/Security:**
- Check firewall rules
- Verify API key permissions
- If Radarr uses a self-signed HTTPS certificate, prefer HTTP internally or install a trusted cert on Radarr/reverse proxy (Boxarr does not expose a verify_ssl toggle).

### API Key Issues

#### Invalid API Key

1. **Get correct key from Radarr:**
   - Settings → General → Security → API Key
   - Copy entire key (32 characters)

2. **Check for spaces/typos:**
   ```yaml
   # Correct
   api_key: "abc123def456ghi789jkl012mno345pq"
   
   # Wrong (spaces)
   api_key: " abc123def456ghi789jkl012mno345pq "
   ```

3. **Verify in logs:**
   ```bash
   grep "API key" /config/logs/boxarr.log
   ```

## 📊 Box Office Data Issues

### No Current Week Data

#### Causes
- It's early in the week (data updates Tuesday)
- Box Office Mojo is down
- Network issues

#### Solutions

1. **Trigger manual update:**
   - Setup (/setup) → Scheduler Debug → Trigger Now
   - Or via API: `POST /api/scheduler/trigger`

2. **Check data source:**
   ```bash
   curl -I https://www.boxofficemojo.com/weekly/
   ```

3. **Verify scheduler:**
   - Check if enabled (Setup → Enable Automatic Updates)
   - Verify cron expression (default: `0 23 * * 2`)
   - Timezone: set `boxarr.scheduler.timezone` in `/config/local.yaml` or env `BOXARR_SCHEDULER_TIMEZONE` (default `America/New_York`).

### Box Office Fetch Timeouts

#### Symptoms
- Logs show "Failed to fetch box office data after 3 attempts"
- The current week never populates on slow connections

#### Solutions

Boxarr retries each Box Office Mojo request up to 3 times (2s then 4s backoff). If it still times out, raise the timeout:

- **Config/settings**: increase `boxoffice_timeout` (seconds, range 5–600, default 120)
- **Environment variable**: set `BOXOFFICE_TIMEOUT=300` and restart

The Radarr request timeout is controlled separately by `radarr_timeout` (env `RADARR_TIMEOUT`). Both timeouts are preserved when you save configuration.

### Movies Not Matching

#### Common Mismatches

| Box Office Title | Radarr Title | Issue |
|-----------------|--------------|-------|
| "F9: The Fast Saga" | "Fast & Furious 9" | Subtitle difference |
| "Black Widow (2021)" | "Black Widow" | Year in title |
| "The Suicide Squad" | "Suicide Squad" | Article difference |

#### Solutions

1. **IMDb matching:** Boxarr first tries to match by IMDb ID (extracted from Box Office Mojo release pages). If the release page is unavailable or lacks an IMDb link, matching falls back to title-based strategies.

2. **Manual addition:**
   - Click "Add to Radarr"
   - Search TMDB
   - Select correct movie

3. **Add the movie manually in Radarr if needed**, then refresh the week:
   ```bash
   curl -X POST http://localhost:8888/api/scheduler/update-week \
     -H 'Content-Type: application/json' \
     -d '{"year": 2024, "week": 45}'
   ```

4. **Check logs for details:**
   ```bash
   grep "Matching failed" /config/logs/boxarr.log
   ```

### Missing Posters/TMDB IDs in Older Weeks

If some entries in historical weeks lack posters or TMDB IDs:

1. Preview the issue:
   ```bash
   curl http://localhost:8888/api/admin/check-missing-metadata | jq .
   ```
2. Repair (Server‑Sent Events stream):
   ```bash
   curl -N -X POST http://localhost:8888/api/admin/repair-missing-metadata \
     -H 'Content-Type: application/json' \
     -d '{"dry_run": false, "rate_limit_delay": 250}'
   ```

### A Week Page Won't Load

If a single week's data file becomes truncated or corrupt (for example, an interrupted write), that week now returns a **404** ("Week data is unavailable or corrupted") instead of crashing the app with a 500, and the dashboard skips it when picking the most recent week. New week files are written atomically, so this is rare. Use the week's **Regenerate** button (or `POST /api/scheduler/update-week`) to rebuild it.

## 🎬 Movie Management Issues

### Movies Not Being Added

#### Auto-Add Not Working

1. **Verify auto-add is enabled:**
   - Setup (/setup) → Auto-Add → Enable

2. **Check filters:**
   - Genre filters might be excluding movies
   - Age rating filters active
   - Top X limit too restrictive
   - **Language filter** might be excluding non-English movies (check Settings → Filter → Language Filter). Whitelist mode is fail-closed and matches Radarr's own language names: if none of the whitelisted names exist in your Radarr's vocabulary, *every* auto-add is blocked and the log carries a `WARNING` naming the unmatchable entries.
   - **Minimum weekend gross** threshold may be above the movie's weekend take (a domestic-sized threshold filters out an entire small-market chart)
   - **Ignore list** — the movie may be ignored (check `GET /api/movies/ignore`)

3. **Review logs:**
   ```bash
   grep "Auto-add" /config/logs/boxarr.log
   tail -f /config/logs/boxarr.log | grep "Skipping"
   ```

#### Add Button Not Working

1. **Check Radarr connection**
2. **Verify quality profile exists**
3. **Ensure root folder is available**
4. **Check browser console for errors**

### Quality Upgrade Issues

#### Upgrade Not Available

- Ensure upgrade profile is different from current
- Check if movie is already at highest quality
- Verify profile exists in Radarr

#### Upgrade Not Triggering Download

1. **Check Radarr settings:**
   - Enable "Upgrade Until Quality Met"
   - Verify cutoff settings

2. **Manual search:**
   - Go to Radarr
   - Manual search for movie
   - Check available releases

## 🗂️ Genre Folder Issues

### Movies Going to Wrong Folder

![Folder Mismatch](screenshots/folder-mismatch.png)

#### Diagnosis

1. **Check rule evaluation (logs):**
   ```bash
   egrep -i "genre-mapped root folder|Using default root folder" /config/logs/boxarr.log
   ```

2. **Test a suggestion (API):**
   ```bash
   curl -X POST http://localhost:8888/api/movies/root-folders/suggest \
     -H 'Content-Type: application/json' \
     -d '["Action", "Comedy"]'
   ```

#### Common Issues

| Problem | Cause | Solution |
|---------|-------|----------|
| All to default | No rules match | Check genre spelling |
| Wrong priority | Rules out of order | Reorder rules |
| Folder not found | Path missing in Radarr | Add root folder |

### Root Folder Not Available

1. **Add to Radarr first:**
   - Radarr → Settings → Media Management
   - Add Root Folder

2. **Check permissions:**
   ```bash
   docker exec radarr ls -la /path/to/folder
   ```

3. **Verify mount points:**
   ```yaml
   volumes:
     - /host/path:/container/path
   ```

## 📅 Scheduler Problems

### Scheduler Not Running

#### Check Status

```bash
# View scheduler status
curl http://localhost:8888/api/scheduler/status

# Check logs
grep "Scheduler" /config/logs/boxarr.log
```

#### Common Fixes

1. **Enable scheduler:**
   - Settings → Scheduler → Enable

2. **Fix cron expression:**
   ```
   Valid: 0 23 * * 2
   Invalid: 0 23 * * TUE
   ```

3. **Restart application:**
  ```bash
  docker restart boxarr
  ```

### Wrong Execution Time

1. **Check timezone:**
   ```bash
   docker exec boxarr date
   ```

2. **Set scheduler timezone:**
   - In `/config/local.yaml`:
     ```yaml
     boxarr:
       scheduler:
         timezone: America/Los_Angeles
     ```
   - Or set `BOXARR_SCHEDULER_TIMEZONE=America/Los_Angeles` and restart.
   - **Fallback:** If `BOXARR_SCHEDULER_TIMEZONE` is not set, Boxarr uses the `TZ` environment variable (defaults to `America/New_York`).

3. **Verify in logs:**
   ```bash
   grep "Next run" /config/logs/boxarr.log
   ```

## 🐳 Docker Issues

### Container Won't Start

```bash
# Check logs
docker logs boxarr

# Common issues:
# - Port already in use
# - Volume permissions
# - Image not found
```

#### Port Conflicts

```bash
# Find what's using port 8888
lsof -i :8888

# Use different port
docker run -p 8889:8888 ...
```

#### Permission Issues

```bash
# Set correct ownership for bind-mounted config directory
chown -R 1000:1000 /path/to/config
```

Ensure the directory is writable by the container’s user. (PUID/PGID env vars are not used by the official image.)

### Container Crashes

1. **Check resources:**
   ```bash
   docker stats boxarr
   ```

2. **Increase memory limit:**
   ```yaml
   deploy:
     resources:
       limits:
         memory: 512M
   ```

3. **View crash logs:**
   ```bash
   docker logs boxarr --tail 50
   ```

## 🌐 Web Interface Issues

### Page Not Loading

#### Browser Console Errors

1. **Open Developer Tools** (F12)
2. **Check Console tab** for errors
3. **Check Network tab** for failed requests

#### Common Fixes

- Clear browser cache
- Try incognito/private mode
- Disable browser extensions
- Check reverse proxy config

### CSS/Styling Issues

1. **Force refresh:** Ctrl+Shift+R
2. **Check base URL:** Ensure correct if using reverse proxy
3. **Verify static files:** Check `/static/` accessibility

### "Cross-site request blocked" (403)

Since v2.1.2, Boxarr refuses changes that a browser sends from another website, and it recognises its own pages by an `X-Boxarr-Request` header (see [API Reference](API-Reference#cross-site-protection)).

1. **Reload the page:** a tab opened before the upgrade still runs the old script, which does not send the header.
2. **Check your reverse proxy:** nginx, Traefik and Caddy pass the header by default. A proxy configured to strip unknown request headers must let `X-Boxarr-Request` through.
3. **Check the logs:** each refusal is logged at WARNING as `Blocked cross-site ...` with the request's `Origin`, `Sec-Fetch-Site` and host headers.

## 🔐 Security Notes

Boxarr does not currently include built‑in authentication. To restrict access:

1. **Use a reverse proxy** (nginx/Traefik/Caddy) to add Basic Auth or SSO.
2. **Restrict network access** (bind to private interfaces, firewall rules).

Firewall checks:
  ```bash
  ufw status
  iptables -L
  ```

### SSL Certificate Errors
- For internal connections to Radarr, prefer HTTP or a trusted HTTPS certificate.
- If you must trust a private CA, install it into the container’s trust store (advanced; base image dependent) or terminate TLS at your reverse proxy with a trusted cert.

## 📝 Configuration Issues

### Settings Not Saving

1. **Check permissions:**
  ```bash
  ls -la /config/local.yaml
  ```

2. **Verify YAML syntax:**
   ```bash
   docker exec boxarr python - <<'PY'
   import yaml,sys
   yaml.safe_load(open('/config/local.yaml'))
   print('OK')
   PY
   ```

3. **Check disk space:**
   ```bash
   df -h /config
   ```

### Configuration Reset

> **Automatic recovery (v2.0.0+):** If `/config/local.yaml` is unreadable (corrupt YAML or an unexpected shape), Boxarr no longer crashes on startup. It preserves the original file as `local.yaml.broken` (a timestamp suffix is added if a `.broken` backup already exists) and boots into setup mode with defaults, so your original settings are kept for inspection. Since v2.1.2 this also covers values YAML cannot build, such as an impossible date, and saving the setup page over an unreadable file backs it up to `local.yaml.broken` first.

If configuration is corrupted:

1. **Backup current:**
  ```bash
  cp /config/local.yaml /config/local.yaml.bak
  ```

2. **Reset to default:**
   - Stop Boxarr
   - Delete `/config/local.yaml`
   - Start Boxarr and re-run setup at `/setup`

3. **Reconfigure:** Use web UI setup wizard

## 🔄 Update Issues

### Update Failed

1. **Pull latest image:**
  ```bash
  docker pull ghcr.io/iongpt/boxarr:latest
  ```

2. **Check running version:**
   ```bash
   curl http://localhost:8888/api/health | jq .version
   ```

3. **Force recreate:**
   ```bash
   docker compose up -d --force-recreate
   ```

## 📈 Performance Notes

### Slow Response Times

1. **Check resources:**
   ```bash
   docker stats boxarr
   htop
   ```

2. **Reduce historical scan cost:**
   ```bash
   # Optionally remove very old weekly pages to speed up scans
   rm /config/weekly_pages/2023*.json
   ```

3. **Reduce logging:** set `BOXARR_LOG_LEVEL=WARNING` (or `LOG_LEVEL`, or `log_level` in `/config/local.yaml`; see [Enable Debug Logging](#enable-debug-logging)) and restart.

### High Memory Usage
- Limit the number of concurrent dashboard tabs and/or lower page size.
- Consider removing very old weekly pages if you have thousands of files.

## 🆘 Getting Additional Help

### Collect Debug Information

```bash
# Create debug bundle
docker exec boxarr sh -c '
  echo "=== System Info ===" > /tmp/debug.txt
  uname -a >> /tmp/debug.txt
  echo "=== Python Version ===" >> /tmp/debug.txt
  python --version >> /tmp/debug.txt
  echo "=== Config ===" >> /tmp/debug.txt
  cat /config/local.yaml | sed "s/api_key:.*/api_key: REDACTED/" >> /tmp/debug.txt
  echo "=== Recent Logs ===" >> /tmp/debug.txt
  tail -n 100 /config/logs/boxarr.log >> /tmp/debug.txt
'
docker cp boxarr:/tmp/debug.txt ./boxarr-debug.txt
```

### Report Issues

When reporting issues, include:

1. **Boxarr version**
2. **Docker/Python version**
3. **Configuration (redact sensitive)**
4. **Error messages**
5. **Steps to reproduce**
6. **Debug logs**

### Community Support

- [GitHub Discussions](https://github.com/iongpt/boxarr/discussions)
- [Issue Tracker](https://github.com/iongpt/boxarr/issues)

---

[Home](Home) | [FAQ →](FAQ)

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
- **Test Connection** on the setup page shows "✗ Could not connect to Radarr. Check URL and API key." and leaves **Save Configuration** greyed out. Before v2.2.1 the page showed no text, only the greyed-out button
- `Failed to connect to Radarr` (for example connection refused) or `Radarr API error` (for example a timeout) in `/config/logs/boxarr.log`

#### Solutions

**1. Verify Radarr is running:**
```bash
# Check Radarr status
curl http://radarr-ip:7878/api/v3/system/status?apikey=YOUR_API_KEY
```

**2. Check network connectivity:**
```bash
# From the Boxarr container (the image includes curl)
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
- Verify the API key (see below)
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
- Box Office Mojo has not published the chart yet: from Monday on, Boxarr asks for the weekend that has just ended (on Friday to Sunday, the weekend before). The default schedule runs on Wednesday.
- Box Office Mojo is down
- Network issues

#### Solutions

1. **Trigger manual update:**
   - Setup (/setup) → Scheduler Debug → Trigger Now
   - Or **Update Last Week** on the dashboard (/dashboard)
   - Or via API: `POST /api/scheduler/trigger`

2. **Check data source:** each fetch logs the chart URL it asks for.
   ```bash
   grep "Fetching box office data from" /config/logs/boxarr.log | tail -1
   curl -I "<the URL from that line>"
   ```

3. **Verify scheduler:**
   - Check if enabled (Setup → Enable Automatic Updates)
   - Verify cron expression (default: `0 23 * * 2`, which is **Wednesday** at 23:00: days count from Monday=0)
   - Timezone: see [Wrong Execution Time](#wrong-execution-time) (default `America/New_York`).

### A Region Failed or Shows a Warning

With several box office regions, a region that cannot be fetched does not stop the others (since v2.2.0). The weekly page names it with ⚠️ on its Regions line and shows a banner:

- **"the chart could not be fetched; its movies are missing from this week"**: the week was written without that region.
- **"the last update could not fetch this chart, so the chart fetched on ... is shown"**: the region kept its rows from the week stored before.
- **"Box Office Mojo has no chart for this weekend"**: not an error; Box Office Mojo published no chart for that region.

The log has the error (`Could not fetch the FR chart for 2026W44: ...`) and the run's summary (`Updated week 2026W44; FR failed`). For a scheduled run or Trigger Now, `GET /api/scheduler/history` also gives it in `error`. Press **Regenerate** on the week to try again.

A week stored before v2.2.0 is not updated while any region fails: the update reports "France failed, so the stored week was kept as it was" and the old week stays. It is replaced once every region answers.

### Box Office Mojo Has No Market for a Code

The log or the run says `Box Office Mojo has no market 'UK' (did you mean GB?): it returned the domestic chart instead`. Box Office Mojo answers a code it does not know with the US & Canada chart; since v2.2.0 Boxarr fails that region instead of storing the wrong chart. With only that region configured, the run fails. Use the code Box Office Mojo uses (`GB` for the United Kingdom): untick "UK (not in list)" in Setup → Box Office Regions and tick **United Kingdom**, or fix `box_office_region` / `BOXARR_FEATURES_BOX_OFFICE_REGION`.

### Box Office Fetch Timeouts

#### Symptoms
- Logs show "Failed to fetch box office data after 3 attempts"
- The current week never populates on slow connections

#### Solutions

Boxarr tries each weekend chart request up to 3 times (2s then 4s backoff) when it times out or cannot connect. If it still times out, raise the timeout (the setup page has no field for it):

- **`/config/local.yaml`**: set the top-level `boxoffice_timeout` (seconds, range 5–600, default 120) and restart
- **Environment variable**: set `BOXOFFICE_TIMEOUT=300` and restart

The Radarr request timeout is controlled separately by `radarr_timeout` (env `RADARR_TIMEOUT`). Both timeouts are preserved when you save configuration.

### Movies Not Matching

#### Common Mismatches

Title matching ignores case, punctuation and a leading article, and handles a year in brackets ("Black Widow (2021)") and Roman numerals. A title that differs more can stay unmatched:

| Box Office Title | Radarr Title | Issue |
|-----------------|--------------|-------|
| "F9: The Fast Saga" | "Fast & Furious 9" | Different title |

#### Solutions

1. **IMDb matching:** Boxarr first tries to match by IMDb ID (extracted from Box Office Mojo release pages). If the release page is unavailable or lacks an IMDb link, matching falls back to title-based strategies. A title match to a library film with a different IMDb ID is refused. Since v2.2.1, a chart film with an IMDb ID matches a library film without one only by its whole title ([details](Box-Office-Tracking#imdb-id-extraction)); press **Refresh Radarr Status** on the Overview page to link such a film by its TMDB ID.

2. **Add to Radarr:** press it on the film's card and confirm. Boxarr picks the film by the card's TMDB ID, else the title search result with Box Office Mojo's IMDb ID (or the card's year); there is no search dialog. If Radarr already has that film, nothing is added and the stored weeks are linked to it.

3. **Add the movie manually in Radarr if needed**, then refresh the week (or press **Regenerate** on the week's page):
   ```bash
   curl -X POST http://localhost:8888/api/scheduler/update-week \
     -H 'Content-Type: application/json' \
     -d '{"year": 2024, "week": 45}'
   ```

4. **Check logs for details** (`No match found` lines are logged at DEBUG only):
   ```bash
   grep -E "Matched [0-9]+/|No match found|different IMDb ids" /config/logs/boxarr.log
   ```

### Missing Posters/TMDB IDs in Older Weeks

If some entries in historical weeks lack posters or TMDB IDs, the dashboard (/dashboard) shows a **Fix Missing Data** button that runs the repair below. From the command line:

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

If a single week's data file becomes truncated or corrupt (for example, an interrupted write), that week now returns a **404** ("Week data is unavailable or corrupted") instead of crashing the app with a 500. The dashboard leaves it out of its list, and the widget skips it when picking the most recent week. New week files are written atomically, so this is rare. The week's own **Regenerate** button is on the page that no longer loads, so rebuild it with **Update Historical Week** on the dashboard (or `POST /api/scheduler/update-week`).

## 🎬 Movie Management Issues

### Movies Not Being Added

#### Auto-Add Not Working

1. **Verify auto-add is enabled:**
   - Setup (/setup) → Automation Settings → **Auto-Add Missing Movies**, then Save

2. **Check filters:**
   - Genre filters might be excluding movies
   - Age rating filters active
   - **Maximum Movies to Add** reached: it counts the films actually added per run, across all regions (since v2.2.0)
   - **Language filter** might be excluding non-English movies (check **Enable Language Filter** under Auto-Add Missing Movies in Setup → Automation Settings). Whitelist mode is fail-closed and matches Radarr's own language names: if none of the whitelisted names exist in your Radarr's vocabulary, *every* auto-add is blocked and the log carries a `WARNING` naming the unmatchable entries.
   - **Minimum weekend gross** threshold may be above the movie's weekend take (a domestic-sized threshold filters out an entire small-market chart)
   - **Ignore list** — the movie may be ignored (check `GET /api/movies/ignore`)
   - **Radarr exclusion list** — since v2.3.0 auto-add skips a film you excluded in Radarr (Radarr 5.9+; see [Radarr Exclusions](Configuration-Guide#radarr-exclusions)). Remove it from Radarr's exclusion list, or press **Add to Radarr** on the card
   - **IMDb ID mismatch** — when Box Office Mojo and TMDB disagree on the film's IMDb ID, auto-add skips it (since v2.2.0; see [Add to Radarr Refuses a Film](#add-to-radarr-refuses-a-film))

3. **Review logs:**
   ```bash
   grep -i "auto-add" /config/logs/boxarr.log
   tail -f /config/logs/boxarr.log | grep "Skipping"
   ```

#### Add Button Not Working

1. **Check Radarr connection**
2. **Verify quality profile exists**
3. **Ensure root folder is available**
4. **Check browser console for errors**

#### Add to Radarr Refuses a Film

Since v2.2.0 Boxarr picks the film by Box Office Mojo's IMDb ID. When the lookup finds only a film with another IMDb ID, for example because TMDB does not list a new film yet, the button refuses and names both IDs:

- **"TMDB has no film with IMDb id tt… Its lookup for '…' found …, another film by its IMDb id (tt…), so nothing was added."** Add the film in Radarr directly. Auto-add skips it too, and tries again on later runs.
- **"The card's TMDB film … has IMDb id …, but the charted film is …, so nothing was added."** The stored card still shows the other film. Press **Refresh Radarr Status** on the Overview page or **Regenerate** on the week, then try again.

Weeks stored before v2.2.0 do not store Box Office Mojo's IMDb ID; press **Regenerate** on such a week to get exact-film picks.

### Quality Upgrade Issues

#### Upgrade Not Available

- Turn on **Quality Upgrade Buttons** (Setup → Automation Settings)
- The button only shows for a film whose quality profile is not already the upgrade profile. A week just rebuilt with **Regenerate** or **Update Week** treats the first Radarr profile whose name contains "Ultra" or "UHD" (in any case) or "2160" as the upgrade profile, and uses the configured name only if none does. Press **Refresh Radarr Status** on the Overview page, or wait for the next scheduled run, to check it against the configured name again.
- Verify the upgrade profile exists in Radarr under exactly the name set in **Upgrade Quality Profile** (Setup → Radarr Settings). If it does not, pressing the button shows "Failed to upgrade: Unknown error".

#### Upgrade Not Triggering Download

Boxarr switches the film to the upgrade profile and asks Radarr to search for it. If nothing downloads:

1. **Check Radarr settings:**
   - Check that the upgrade profile allows upgrades
   - Verify its cutoff

2. **Manual search:**
   - Go to Radarr
   - Manual search for movie
   - Check available releases

## 🗂️ Genre Folder Issues

### Movies Going to Wrong Folder

#### Diagnosis

1. **Check rule evaluation (logs):** `Using default root folder` lines are logged at DEBUG only.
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
   - Setup → **Enable Automatic Updates**, then Save. Since v2.2.0 the running scheduler takes the change at once, without a restart, even when updates were off when Boxarr started. If the save shows a warning that the schedule could not be changed, restart Boxarr.
   - **Reload** (Setup → Scheduler Debug) applies the loaded settings again, and since v2.2.0 starts a scheduler that is not running. It does not re-read `/config/local.yaml`.

2. **Check the cron expression:**
   Boxarr reads the cron with APScheduler, which numbers the days from Monday=0 to Sunday=6, not crontab's Sunday=0:
   ```
   0 23 * * 2     Wednesday 23:00 (the default)
   0 23 * * 1     Tuesday 23:00
   0 23 * * TUE   Tuesday 23:00 (day names work too)
   ```
   The setup page writes numeric days from its Update Day and Update Time fields, and each save replaces a hand-written cron.

3. **Restart application** (after editing `/config/local.yaml` or the environment):
  ```bash
  docker restart boxarr
  ```

### Wrong Execution Time

1. **Check the scheduler's timezone:** Setup → Scheduler Debug → **Timezone**, or:
   ```bash
   curl -s http://localhost:8888/api/scheduler/status | jq '.timezone, .next_run_time'
   ```
   Since v2.2.0 the job fires in this zone. Before, it fired in the host's timezone (UTC in the Docker image unless `TZ` was set), whatever `boxarr.scheduler.timezone` said.

2. **Set scheduler timezone:**
   - In `/config/local.yaml`:
     ```yaml
     boxarr:
       scheduler:
         timezone: America/Los_Angeles
     ```
   - Or set `BOXARR_SCHEDULER_TIMEZONE=America/Los_Angeles`, or `TZ=America/Los_Angeles`, and restart.
   - **Order:** `BOXARR_SCHEDULER_TIMEZONE` > `TZ` > `boxarr.scheduler.timezone` > `America/New_York`. If the container sets `TZ` (the Docker examples do), the value in `local.yaml` is not used: change `TZ` instead.
   - **Unknown names:** a zone name Boxarr does not know means the host's timezone, and the log says `Unknown timezone: ...`.

3. **Daylight saving:** a schedule close to a daylight-saving change can skip a week or run twice that weekend (an APScheduler 3.x behaviour). For example, Monday 00:00 (`0 0 * * 0`) in New York skips the Monday after the spring change, and Sunday 01:00 (`0 1 * * 6`) runs twice at the autumn change. Move the schedule away from the change hours; the default Wednesday 23:00 is not affected.

4. **Verify in logs:**
   ```bash
   grep -E "Next scheduled run|Timezone" /config/logs/boxarr.log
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

The official image runs as root and does not use PUID/PGID env vars. If you run it as another user (`--user`, or `user:` in Compose), give that user the bind-mounted config directory:

```bash
chown -R UID:GID /path/to/config
```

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

On the setup page, **Save Configuration** stays greyed out until **Test Connection** succeeds. A failed test greys it out, including the automatic test that runs when the page opens, and so does editing the Radarr URL or API key. Fix the connection and press Test Connection again.

Save also tests the Radarr connection on the server. If that fails, nothing is saved and the save is refused with "Cannot save: Radarr connection failed". A setting that is also set by an environment variable (for example `BOXARR_FEATURES_AUTO_ADD`) is saved to the file, but the variable still wins.

1. **Check permissions:**
  ```bash
  ls -la /config/local.yaml
  ```

2. **Verify YAML syntax:**
   ```bash
   docker exec -i boxarr python - <<'PY'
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
   - Delete `/config/local.yaml`. If there is also a `/config/config.yaml`, rename or delete it too: Boxarr reads it when there is no `local.yaml`, and the first save starts from it
   - Start Boxarr and re-run setup at `/setup`. In Docker the form then starts from the image's bundled `config/default.yaml`, which turns **Auto-Add Missing Movies** on

3. **Reconfigure:** Fill in the setup page again

### Settings in config.yaml Are Ignored

Boxarr reads `/config/local.yaml` when it exists and only otherwise `/config/config.yaml` (see [Settings Files](Configuration-Guide#settings-files)). Once the setup page has saved `local.yaml`, `config.yaml` is no longer read, and the log says so:

```
/config/config.yaml is not read: /config/local.yaml, which the setup page saves to, takes its place. Make changes in /config/local.yaml.
```

Since v2.2.0 the first save copies the settings of `config.yaml` into the new `local.yaml`. If your `local.yaml` was created by an earlier version, copy the settings you still need (such as `url_base`, the scheduler timezone, `log_level`, `radarr.search_for_movie` or the genre root folders) from `config.yaml` into `local.yaml`, then restart.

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

3. **Large Radarr library:** the pages render from Boxarr's stored weeks first, and the Radarr status badges fill in once Boxarr has fetched your library from Radarr. On a large library that first fetch can take a few seconds. Boxarr keeps the library in memory for 2 minutes, so pages opened within that time are fast. To keep it longer, set `cache_ttl_seconds` under `radarr:` in `/config/local.yaml` (10-3600 seconds) or `RADARR_CACHE_TTL_SECONDS`, and restart. A longer time also means a change made in Radarr shows in Boxarr that much later.

4. **Reduce logging:** set `BOXARR_LOG_LEVEL=WARNING` (or `LOG_LEVEL`, or `log_level` in `/config/local.yaml`; see [Enable Debug Logging](#enable-debug-logging)) and restart.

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

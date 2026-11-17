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

Since v2.4.0 Boxarr can ask for a sign-in, or let a reverse proxy that signs people in (Authelia, Authentik) guard it. Sign-in is off until you turn it on in Settings → Security: see [Authentication](Authentication). To restrict access:

1. **Turn sign-in on** in Settings → Security, or by environment ([Authentication](Authentication#forms)).
2. **Restrict network access** (bind to private interfaces, firewall rules).
3. **Put a reverse proxy with HTTPS in front** ([Reverse Proxy Setup](Reverse-Proxy-Setup)).

Firewall checks:
  ```bash
  ufw status
  iptables -L
  ```

### SSL Certificate Errors
- For internal connections to Radarr, prefer HTTP or a trusted HTTPS certificate.
- If you must trust a private CA, install it into the container’s trust store (advanced; base image dependent) or terminate TLS at your reverse proxy with a trusted cert.

## 🔑 Sign-in Issues

These apply since v2.4.0, while sign-in is on. See [Authentication](Authentication) for how sign-in works.

### Locked Out or Forgot the Password

There are three ways back in, each described in [Authentication → Recovery](Authentication#recovery). Each one signs everyone out.

1. **Forms:** set `BOXARR_AUTH_PASSWORD_FILE` (or `BOXARR_AUTH_PASSWORD`) to a new password and restart Boxarr. If the old password was set in Settings → Security, the API key, the widget token, the trusted proxies and every other setting saved there are cleared too, and the log says `Sign in as <username>`.
2. **Reset:** run `docker exec boxarr python -m src.main --auth-reset` (manual install: `python -m src.main --auth-reset`) and restart Boxarr. Sign-in is then off (unless `BOXARR_AUTH_METHOD` sets it), and the username, password, API key, widget token and settings are cleared.
3. **Turn it off for now:** set `BOXARR_AUTH_METHOD=none` and restart. Sign-in stays off while it is set. Save a new username and password in Settings → Security, remove the variable and restart.

After 1 or 3, create a new API key in Settings → Security if you use one. After 2, turning sign-in on again makes one; if `BOXARR_AUTH_METHOD` kept sign-in on, create one.

### "Boxarr is locked" (503)

**Symptoms:**
- Every page shows **Boxarr is locked** with a list of problems.
- The API answers 503 with `X-Boxarr-Auth: locked` and a `problems` list.
- Only `/api/health` and the static files answer. The Docker healthcheck still reports healthy, because `/api/health` answers.

The sign-in settings are invalid, and Boxarr refuses to guess. The log names the problem (a variable, a file or a key, never a value), then:

```
Authentication is locked: only /api/health and static files answer. Fix the problem above, or set BOXARR_AUTH_METHOD=none and restart.
```

An invalid `BOXARR_AUTH_*` variable locks Boxarr even if sign-in was never set up. Common problems:

| Message | Fix |
|---------|-----|
| `BOXARR_AUTH_METHOD has an unknown value (use forms, external, none)`, or the same for another variable | Correct the value, or remove the variable |
| `BOXARR_AUTH_SESSION_HOURS must be a whole number from 1 to 168` (or `REMEMBER_DAYS`, 0 to 90) | Correct the value |
| `Set only one of BOXARR_AUTH_PASSWORD_FILE, BOXARR_AUTH_PASSWORD, BOXARR_AUTH_PASSWORD_HASH (...)` | Keep one of them |
| `BOXARR_AUTH_PASSWORD_FILE names a file that cannot be read` | Check the path and the mount. A Compose secret is at `/run/secrets/<name>` |
| `BOXARR_AUTH_PASSWORD_FILE: The password must be at least 12 characters.` | Use a longer password |
| `BOXARR_AUTH_PASSWORD_HASH is not a valid password hash: ...` | Paste the whole line that `--hash-password` printed |
| `BOXARR_AUTH_API_KEY must be 32 to 1024 printable ASCII characters without spaces` | Use a longer key, without spaces |
| `BOXARR_AUTH_WIDGET_TOKEN must be bxw_ followed by 16 to 128 letters, digits, - or _` | Correct the token, or remove the variable and let Boxarr make one |
| `BOXARR_AUTH_TRUSTED_PROXIES: entry 2 is not an IP address or network` | Correct that entry |
| `BOXARR_AUTH_TRUSTED_PROXIES: entry 1 has a zone (%), which no proxy needs` | Remove the zone (`%eth0`) from that entry. In `auth.json` the same entry makes the file invalid (row below) |
| `the password from BOXARR_AUTH_PASSWORD_FILE replaces the one set in Settings → Security, so /config/auth.json must start over, but it could not be written (PermissionError): make its directory writable and restart Boxarr` | Make the directory that holds `auth.json` writable for Boxarr and restart. `auth.json` then [starts over](Authentication#passwords-from-the-environment) |
| `BOXARR_AUTH_USERNAME, BOXARR_AUTH_PASSWORD_FILE set, but BOXARR_AUTH_METHOD is not: set BOXARR_AUTH_METHOD=forms (or none)` | Add `BOXARR_AUTH_METHOD=forms` |
| `forms needs a username: ...` or `forms needs a password: ...` | Set `BOXARR_AUTH_USERNAME` or `BOXARR_AUTH_PASSWORD_FILE`. Or set `BOXARR_AUTH_METHOD=none`, restart and set them in Settings → Security |
| `BOXARR_AUTH_METHOD=external needs BOXARR_AUTH_TRUSTED_PROXIES: set it to your reverse proxy's address and restart Boxarr (FORWARDED_ALLOW_IPS does not count), ...` | Set `BOXARR_AUTH_TRUSTED_PROXIES` to the proxy's address |
| `...names no address Boxarr will trust (never *, /0 or a network broader than /8 or /16)...` | List the proxy's own address |
| `/config/auth.json says method external, which needs BOXARR_AUTH_TRUSTED_PROXIES: ...` | Set `BOXARR_AUTH_TRUSTED_PROXIES`, or run `--auth-reset` |
| `/config/auth.json is not valid JSON; it was copied to /config/auth.json.broken`, or `is not valid: ...`, `cannot be read`, `is a link whose target is missing` | Run `--auth-reset`, or put back a good `auth.json` from a backup |
| `Boxarr could not read its authentication settings; the log names the error` | Read the ERROR logged before it |

To get in before you fix it, set `BOXARR_AUTH_METHOD=none` and restart: it turns sign-in off and overrides a broken `auth.json` and invalid variables. For a problem in `auth.json`, you can also run `docker exec boxarr python -m src.main --auth-reset` and restart.

### "Open Boxarr through your proxy" (403)

Under External, a request whose connection does not come from a trusted proxy gets this page, or a 403 JSON answer with `X-Boxarr-Auth: proxy-required`. The page names the address the request came from, and the log says:

```
Refused a request from 172.17.0.1: external sign-in lets in only connections from the trusted proxies (BOXARR_AUTH_TRUSTED_PROXIES)
```

- Open Boxarr at the address your proxy serves, not at its own port.
- If the named address is your proxy (its container may have a new address), add it to `BOXARR_AUTH_TRUSTED_PROXIES` and restart Boxarr. List every proxy there: the variable replaces the list saved in Settings.
- If the named address is the Docker gateway, the request came through Boxarr's published port, not through the proxy. Do not trust the gateway: it would let everyone in ([why](Authentication#before-you-use-external)).
- A script can send the API key in the `X-Api-Key` header instead.

### Signed In, but the Sign-in Does Not Stick

After a correct password, the login page checks that the sign-in cookie came back before it moves on. Settings → Security does the same after you turn sign-in on. When the cookie did not come back, the page says why:

| Message | Cause | Fix |
|---------|-------|-----|
| `...the browser dropped the sign-in cookie: it is marked Secure and this page is plain http...` | **Secure cookie** is **Always** (or `BOXARR_AUTH_COOKIE_SECURE=always`) and Boxarr is opened over http | Open Boxarr over https, or set it to `auto` |
| `...the browser blocked the sign-in cookie in this frame...` | Boxarr runs inside a dashboard on another site (Organizr, Homarr) | Open Boxarr in its own tab, or serve both from the same site |
| `...the sign-in cookie is for /boxarr/ and this page is at ...` | The proxy changes the URL base | Set `BOXARR_URL_BASE` to the path the browser sees, and have the proxy pass that path through unchanged |
| `...the browser did not send the sign-in cookie back...` | Cookies are blocked for the site, or the proxy rewrote the cookie's Path (nginx `proxy_cookie_path`) | Allow cookies for the site, and have the proxy pass the cookie unchanged |

Other cases:

- **Signed out after a while:** a sign-in without **Keep me signed in** ends after 12 hours without use and when the browser closes. See [Sessions and cookies](Authentication#sessions-and-cookies). The page then shows **Your session has expired. Sign in again**.
- **Behind an https proxy, the cookie is not marked Secure:** with `auto`, Boxarr trusts the proxy's `X-Forwarded-Proto` only when the proxy is in `BOXARR_AUTH_TRUSTED_PROXIES`. Sign-in still works.

### API Calls Return 401

While sign-in is on, every API call needs the API key, sent in a header, or a signed-in browser. The `X-Boxarr-Auth` header of the 401 says why:

- `login-required`, `Authentication required. Sign in again.`: no key was sent. Add `-H "X-Api-Key: <your key>"`.
- `Authentication required. An API key in the URL is ignored: send it in the X-Api-Key header.`: move the key from `?apikey=` to the header.
- `invalid-key`, `Invalid API key.`: the key is wrong, revoked or regenerated. Create a new one in Settings → Security and update Homepage, Home Assistant and your scripts. A wrong key is refused even when the browser is signed in. The log says `Invalid API key from <address>`.
- `Authorization: Bearer` counts only for a key that starts with `bxk_`. Send a key set by `BOXARR_AUTH_API_KEY` without that prefix in `X-Api-Key`.

Related answers:

- **403 `API keys cannot manage authentication.`**: the `/api/auth/...` routes need a signed-in browser.
- **A widget answers 401** with `X-Boxarr-Auth: invalid-token` or `login-required`: the widgets need their token. Copy the current embed URL from Settings → Security → **Widgets**.
- **`/api/health` answers only `{"status": "healthy"}`**: expected without a key while sign-in is on. Send the API key to get `version` and `radarr_connected`.

### "Too many attempts" (429)

After 5 wrong passwords for one username from one address within 15 minutes, Boxarr makes each further attempt wait, from 1 up to 30 seconds. The message says how long. There is no lockout, and a restart clears the counts.

If the log says `All failed sign-ins come from 172.18.0.2. If that is your reverse proxy, add it to BOXARR_AUTH_TRUSTED_PROXIES.`, every browser looks like the proxy's address, so they share one count. Add the proxy to `BOXARR_AUTH_TRUSTED_PROXIES`.

### Sign-in Variables Are Ignored

The banner says **Sign-in is off.** and names `BOXARR_AUTH_*` variables that are set but ignored, because `auth.json` says method `none`. That happens after **Keep it open**, after sign-in was turned off, and after `--auth-reset`. The log says `Authentication is off: auth.json says method none, so ... ignored`.

- Set `BOXARR_AUTH_METHOD=forms` and restart, or
- turn sign-in on in Settings → Security. It asks for the password from the variable.

When `auth.json` says External (chosen in Settings) and `BOXARR_AUTH_METHOD` is not set, `BOXARR_AUTH_USERNAME` and the password variables do not turn on the login page either. When something set in Settings still applies, the log warns `auth.json, set in Settings → Security, keeps sign-in external, so ...`. A password variable still confirms changes in Settings → Security. Set `BOXARR_AUTH_METHOD=forms` and restart to use the login page. A new password from the environment then replaces the one set in Settings, and `auth.json` [starts over](Authentication#passwords-from-the-environment). Settings → Security cannot make this switch while a password variable is set: choosing **On** answers `BOXARR_AUTH_PASSWORD_FILE is set: to use Boxarr's own sign-in with it, set BOXARR_AUTH_METHOD=forms and restart Boxarr.`

### A Sign-in You Did Not Set Up

While sign-in is off, after an upgrade or after **Keep it open**, anyone who can reach Boxarr can turn it on with their own password. If Boxarr asks for a password you never set, if Settings → Security shows an API key or trusted proxies you did not make, or if the log warns `BOXARR_AUTH_METHOD=external, and auth.json still holds a sign-in set up in Settings → Security` or `auth.json, set in Settings → Security, keeps sign-in external`, run `--auth-reset`, restart and set sign-in up again. The two warnings say what to keep: see [External over a sign-in set up in Settings](Authentication#external-over-a-sign-in-set-up-in-settings). See [If someone else reached Boxarr first](Authentication#if-someone-else-reached-boxarr-first).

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

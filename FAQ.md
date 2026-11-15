# Frequently Asked Questions

Quick answers to the most common questions about Boxarr.

## 📋 General Questions

### What is Boxarr?

Boxarr is an automated tool that tracks weekly box office data and integrates with Radarr to help you maintain a current movie library with trending films.

### Do I need Radarr to use Boxarr?

**Yes**, Radarr is required. Boxarr is designed as a companion tool that extends Radarr's functionality. You need:
- Radarr v3.0 or higher
- A working Radarr installation with API access

### Is Boxarr free?

Yes, Boxarr is completely free and open source under the GPL v3 license.

### What data source does Boxarr use?

Boxarr fetches box office data from Box Office Mojo, which provides weekly top 10 rankings and revenue information. Boxarr can follow up to 5 of its regional charts at once.

## 🚀 Installation Questions

### Which installation method should I use?

| Method | Best For | Pros | Cons |
|--------|----------|------|------|
| **Docker** | Most users | Easy updates, isolated | Requires Docker |
| **Docker Compose** | Home servers | Easy management | Requires Docker |
| **Manual** | Development | Full control | Manual updates |

### What ports does Boxarr use?

Boxarr uses port **8888** by default. You can change this:

```bash
# Docker
docker run -p 9999:8888 ...

# Manual
BOXARR_PORT=9999 python -m src.main
```

### Can I run multiple instances?

Yes, use different ports and config directories:

```yaml
services:
  boxarr1:
    ports: 
      - 8888:8888
    volumes:
      - ./config1:/config
      
  boxarr2:
    ports:
      - 8889:8888
    volumes:
      - ./config2:/config
```

### How much storage does Boxarr need?

- **Application**: ~50MB
- **Configuration**: ~10MB
- **Weekly data**: ~1MB per week
- **Logs**: ~50MB (rotating)
- **Total recommended**: 200MB minimum

## ⚙️ Configuration Questions

### How do I find my Radarr API key?

1. Open Radarr web interface
2. Go to **Settings → General**
3. Find **Security** section
4. Copy the **API Key** (32 characters)

![API Key Location](screenshots/api-key-location.png)

### What quality profile should I use?

Depends on your needs:

| Priority | Profile | File Size | Use Case |
|----------|---------|-----------|----------|
| **Storage** | HD-720p | ~2-4 GB | Limited space |
| **Balanced** | HD-1080p | ~5-10 GB | Most users |
| **Quality** | Remux-1080p | ~20-40 GB | Enthusiasts |
| **Ultimate** | Ultra-HD | ~50-100 GB | 4K displays |

### Can I change settings after initial setup?

Yes, all settings can be modified through the web interface at any time. Go to **Settings** to adjust configuration.

### How do I reset to default settings?

1. Stop Boxarr
2. Delete `/config/local.yaml`, the file the setup page saves to. If you also wrote a `/config/config.yaml`, delete or rename it too: Boxarr reads it when there is no `local.yaml`, and the next save starts from it
3. Restart Boxarr
4. Complete setup wizard again

Environment variables still apply after a reset. See [Settings Files](Configuration-Guide#settings-files).

### Can I track box office for a country other than the US?

Yes. Tick one or more regions under **Box Office Regions** in Setup/Settings, up to 5 (several since v2.2.0). Boxarr fetches each region's Box Office Mojo weekend chart and merges them into one list per week; a film that charts in several regions appears once, and the weekly page has a tab for each region. Grosses are in **US dollars** for every region — Box Office Mojo publishes all of its regional charts in USD — so no conversion is applied. Changing the regions applies to future fetches — use a week's **Regenerate** button to re-fetch an existing week for the regions configured now. See [Box Office Tracking](Box-Office-Tracking#box-office-regions).

### Why does my UK region fail?

Box Office Mojo files the United Kingdom under `GB`, not `UK`. For a code it has no market for, Box Office Mojo returns the US & Canada chart, so since v2.2.0 Boxarr fails that region with "Box Office Mojo has no market 'UK' (did you mean GB?)" instead of storing the wrong chart. The setup page shows such a code as "UK (not in list)" with the same hint. Untick it and tick **United Kingdom**.

## 🎬 Movie Management Questions

### Why aren't movies being matched?

Common reasons:

1. **Title differences** between Box Office Mojo and TMDB
2. **Year variations** (e.g., "2024" in one but not other)
3. **Special characters** or punctuation differences
4. **Sequel numbering** (Roman numerals vs numbers)

> **Note:** Boxarr first tries to match by **IMDb ID** (extracted from Box Office Mojo release pages) for highest confidence, then falls back to title-based matching.

**Solution**: Use manual add button for mismatched movies.

### Can I exclude certain genres?

Yes, use genre filters:

1. Go to **Settings → Auto-Add**
2. Enable **Genre Filter**
3. Choose **Blacklist** mode
4. Select genres to exclude

### How do I add movies to different folders?

Enable Genre-Based Root Folders:

1. **Settings → Advanced**
2. Enable **Genre-Based Root Folders**
3. Add rules mapping genres to folders
4. Save configuration

### Why isn't auto-add working?

Check these settings:

- ✅ Auto-add is enabled
- ✅ Movie is not on the **ignore list**
- ✅ **Language filter** isn't excluding the movie (whitelist mode is fail-closed — a whitelist of names your Radarr never reports blocks everything, and logs a WARNING saying so)
- ✅ **Minimum weekend gross** threshold isn't above the movie's weekend take (with several regions, its best weekend gross in any of them)
- ✅ Box Office Mojo and TMDB agree on the film's IMDb ID (see [below](#why-cant-i-add-a-film-that-is-on-the-chart))
- ✅ Filters aren't too restrictive
- ✅ Quality profile exists
- ✅ Root folder is available
- ✅ Radarr connection is working

### Can I add movies from previous weeks?

Yes:
1. Navigate to the week you want
2. Click **"Add to Radarr"** for any movie
3. Or use **"Add All Missing"** button

### Why can't I add a film that is on the chart?

If **Add to Radarr** answers "TMDB has no film with IMDb id tt… Its lookup for '…' found '…' (…), another film by its IMDb id (tt…), so nothing was added", Box Office Mojo and TMDB disagree on the film's IMDb ID, for example because the film is new and TMDB does not list it yet. Since v2.2.0 Boxarr treats them as different films: the card shows no poster and no Ignore button, auto-add skips the film, and Add to Radarr refuses instead of adding the other film. Add the film in Radarr directly.

If the message says the card's TMDB film has another IMDb ID than the charted film, the stored card still points at the other film. Press **Refresh Radarr Status** on the Overview page, or **Regenerate** on the week, then try again. Weeks stored before v2.2.0 need **Regenerate** once to get these exact-film picks.

### How do I ignore a movie?

Click the **Ignore** button on any movie card in the weekly view. The movie will be added to the ignore list and marked with an **IGNORED** badge. Ignored movies are automatically skipped by auto-add.

### What is the ignore list?

The ignore list is a per-movie exclusion list stored locally. Movies on this list:
- Display an **IGNORED** badge on the dashboard — or disappear from the lists entirely if **Hide ignored movies** is enabled in Settings → UI (the Overview page's **Ignored** tab still shows them, and each weekly page gets a **Show N ignored** button)
- Are **skipped by auto-add** during scheduled updates
- Can be un-ignored at any time from the Overview page's **Ignored** tab, or via the API (`DELETE /api/movies/ignore/{tmdb_id}`)

You can view all ignored movies via `GET /api/movies/ignore`.

## 📅 Scheduling Questions

### When does Boxarr update?

Default: **Wednesday at 11 PM**, New York time (`America/New_York`). The default cron is `0 23 * * 2`; Boxarr numbers the days from Monday=0, so `2` is Wednesday.

To use another timezone, set `TZ` or `boxarr.scheduler.timezone` (see [Scheduler Timezone](Configuration-Guide#scheduler-timezone)). Since v2.2.0 the job fires in that zone; before, it fired in the host's timezone, which is UTC in Docker unless `TZ` is set.

### Can I change the update schedule?

Yes, in **Settings → Update Day** and **Update Time**. Saving applies the new schedule to the running scheduler, with no restart (since v2.2.0). A custom cron goes in `boxarr.scheduler.cron` in `/config/local.yaml`, but the next save from the setup page replaces it with the two fields' values.

### How do I trigger a manual update?

Three ways:
1. **Settings → Run Now** button
2. API call: `POST /api/scheduler/trigger`
3. Restart the container (if scheduler enabled)

### What happens if an update fails?

- Boxarr logs the error and saves the failed run to the run history (since v2.2.0). **Setup → Scheduler Debug → Last Run** shows "(failed)", with the error on hover
- The stored week is left as it was
- With several regions, a region that fails does not stop the others: they are saved, and the weekly page shows a banner for the failed region (see [When a Region Fails](Box-Office-Tracking#when-a-region-fails))
- To retry, press **Trigger Now** or the week's **Regenerate** button
- Check logs for error details

## 🗂️ Genre Folders Questions

### How do genre folders work?

1. Boxarr gets movie genres from TMDB
2. Evaluates your rules in priority order
3. First matching rule determines folder
4. Falls back to default if no match

### Can I use multiple genres in one rule?

Yes:
```yaml
- genres: ["Action", "Adventure", "Science Fiction"]
  root_folder: "/movies/action"
```

Any movie with ANY of these genres will match.

### What if a movie has multiple matching genres?

The **first matching rule** (by priority) wins:

```yaml
mappings:
  - genres: ["Horror"]     # Priority 0
    root_folder: "/scary"
  - genres: ["Comedy"]      # Priority 1
    root_folder: "/funny"
```

A Horror-Comedy goes to `/scary` (first match).

### Can I test my folder rules?

Yes, use the test interface:
1. **Settings → Advanced → Genre Folders**
2. Click **Test Rules**
3. Enter genres
4. See which folder matches

## 🐳 Docker Questions

### How do I update the Docker container?

```bash
# Docker Compose
docker-compose pull
docker-compose up -d

# Docker run
docker stop boxarr
docker rm boxarr
docker pull ghcr.io/iongpt/boxarr:latest
# Re-run your docker run command
```

### How do I access logs in Docker?

```bash
# View logs
docker logs boxarr

# Follow logs
docker logs -f boxarr

# Last 100 lines
docker logs --tail 100 boxarr

# Application logs
docker exec boxarr cat /config/logs/boxarr.log
```

### Can I use Docker networks?

Yes, recommended for container communication:

```yaml
services:
  boxarr:
    networks:
      - media
  radarr:
    networks:
      - media

networks:
  media:
    driver: bridge
```

Then use `http://radarr:7878` as URL.

### How do I backup Docker data?

```bash
# Stop container
docker stop boxarr

# Backup config
tar -czf boxarr-backup.tar.gz /path/to/config

# Start container
docker start boxarr
```

## 🔒 Security Questions

### Is Boxarr designed for internet exposure?

**No.** Boxarr is designed for local network use only:
- **No built-in authentication** - Anyone with access can modify settings
- **No user management** - Single-user design
- **No encryption** - HTTP only, no HTTPS support
- **Full control access** - Can trigger downloads and modify Radarr

⚠️ **Important**: Boxarr should ONLY be accessible within your trusted local network.

### How should I access Boxarr remotely?

For remote access, use one of these secure methods:

1. **VPN** (Recommended)
   - Connect to your home network via VPN
   - Access Boxarr as if you were local
   - Most secure option

2. **Reverse Proxy with Authentication**
   ```nginx
   location /boxarr/ {
       auth_basic "Restricted";
       auth_basic_user_file /etc/nginx/.htpasswd;
       proxy_pass http://localhost:8888/;
   }
   ```

3. **SSH Tunnel**
   ```bash
   ssh -L 8888:localhost:8888 your-server
   # Then access via http://localhost:8888
   ```

### What are the security implications?

Since Boxarr has no authentication:
- ⚠️ **Anyone on your network can access it**
- ⚠️ **They can change all settings**
- ⚠️ **They can trigger movie downloads**
- ⚠️ **They can access your Radarr through it**

This is by design - Boxarr trusts your local network.

Since v2.1.2, other websites open in your browser can no longer read your Radarr API key or change Boxarr through your browser. This is not a login: anyone who can reach Boxarr directly can still do everything listed above.

### Are my Radarr credentials safe?

Yes, with caveats:
- Stored locally in `/config/local.yaml` (written with mode 0600)
- Never transmitted to external services
- Only used for Radarr API calls
- Never sent to the browser (since v2.1.2): the setup page shows an empty key field ("Stored - leave blank to keep"), and the API returns `***` instead of the key
- **BUT** anyone with Boxarr access can still change settings and use your Radarr through Boxarr, because there is no login

### How can I improve security?

1. **Network isolation** - Run on isolated VLAN
2. **Firewall rules** - Restrict access to specific IPs
3. **Container restrictions** - Use Docker's security features
4. **Regular updates** - Keep Boxarr updated
5. **Monitor access** - Check logs regularly

## 🌐 Network Questions

### Can Boxarr work with remote Radarr?

Yes, as long as:
- Radarr is accessible via network
- Firewall allows connection
- API key is valid

### Does Boxarr need internet access?

Yes, for:
- Fetching box office data
- TMDB movie information
- Movie posters

No internet needed for:
- Viewing cached data
- Managing existing movies

### Can I use a proxy?

Yes, configure in environment:

```bash
HTTP_PROXY=http://proxy:8080
HTTPS_PROXY=http://proxy:8080
```

### Why can't Boxarr connect to Radarr?

Common issues:
1. **Wrong URL** - Include http:// and port
2. **Firewall** - Check rules
3. **Docker networking** - Use container names
4. **API key** - Verify it's correct

## 🎨 UI Questions

### Can I change the theme?

Yes! Boxarr supports **Dark**, **Light**, and **Auto** (follows system preference) themes. Go to **Settings → UI → Theme** to switch. The default theme is Light.

> **Note:** If you previously used the legacy "purple" or "blue" theme, it has been automatically migrated to Light.

### Is there a mobile app?

No dedicated app, but the web interface is fully responsive and works well on mobile devices.

### Can I customize the dashboard?

Yes, several customization options are available:
- **Cards per row** — configurable per breakpoint (mobile, tablet, desktop, 4K)
- **Show/hide descriptions** — toggle movie descriptions on cards
- **Hide downloaded movies** — show only missing
- **Show/hide revenue data**

### How do I export data?

Currently manual via API:
```bash
# A week's chart (rank, title, weekend and total gross), fetched again from Box Office Mojo
curl http://localhost:8888/api/boxoffice/history/2024/W45 > week45.json

# The current week, matched with Radarr
curl http://localhost:8888/api/boxoffice/current > current.json

# One region's chart (default: the first configured region)
curl 'http://localhost:8888/api/boxoffice/history/2024/W45?region=FR' > week45-fr.json
```

The data Boxarr stored for each week is also a JSON file, for example `/config/weekly_pages/2024W45.json`.

## 🔧 Troubleshooting Questions

### Where are the logs?

- **Docker**: `docker logs boxarr`
- **File**: `/config/logs/boxarr.log`
- **Web UI**: Settings → Logs (planned)

### How do I enable debug logging?

There is no logging setting in the web UI. Use one of these, then restart:

1. **Environment variable**: `BOXARR_LOG_LEVEL=DEBUG` (or `LOG_LEVEL=DEBUG`)
2. **Config file**: `log_level: "DEBUG"` at the top level of `/config/local.yaml`
3. **Command line** (manual install): `python -m src.main --log-level DEBUG`

If more than one is set, the order is `--log-level` > `BOXARR_LOG_LEVEL` > `LOG_LEVEL` > `local.yaml` > INFO. Level names are case-insensitive, and `WARN` is accepted.

### What do the status colors mean?

| Color | Status | Meaning |
|-------|--------|---------|
| 🟢 Green | Downloaded | In your library |
| 🔵 Blue | Downloading | Currently downloading |
| 🟠 Orange | Missing | In Radarr, not downloaded |
| 🔴 Red | Not in Radarr | Need to add |
| 🟣 Purple | In Cinemas | Not yet available |

### How do I report a bug?

1. Check [existing issues](https://github.com/iongpt/boxarr/issues)
2. Collect debug info
3. Create [new issue](https://github.com/iongpt/boxarr/issues/new) with:
   - Version
   - Steps to reproduce
   - Error messages
   - Logs

## 📊 Data Questions

### How long is data kept?

Default: **52 weeks** (1 year)

Configurable in settings or config file.

### Can I delete old weeks?

Yes:
1. Go to dashboard
2. Find the week
3. Click delete button
4. Confirm deletion

### Where is data stored?

- **Configuration**: `/config/local.yaml`, which the setup page writes. A hand-written `/config/config.yaml` is read only while there is no `local.yaml` ([details](Configuration-Guide#settings-files))
- **Weekly data**: `/config/weekly_pages/`
- **Logs**: `/config/logs/`

### Can I backup my data?

Yes, backup the entire `/config` directory:
```bash
tar -czf boxarr-backup.tar.gz /config
```

## 🚀 Advanced Questions

### Can I use the API?

Yes, full REST API available:
- Documentation: `http://localhost:8888/api/docs`
- See [API Reference](API-Reference)

### Can I contribute to development?

Yes! We welcome contributions:
1. Fork the repository
2. Create feature branch
3. Submit pull request
4. See [Contributing Guide](Contributing)

### Is there a roadmap?

Check our [GitHub Projects](https://github.com/iongpt/boxarr/projects) for planned features.

### How do I request features?

Create a [discussion](https://github.com/iongpt/boxarr/discussions) or [issue](https://github.com/iongpt/boxarr/issues) with your idea.

## 🆘 Getting More Help

Still have questions?

1. 📖 Check the [full documentation](Home)
2. 🔧 Review [Troubleshooting Guide](Troubleshooting)
3. 💬 Ask in [Discussions](https://github.com/iongpt/boxarr/discussions)
4. 🐛 Report [Issues](https://github.com/iongpt/boxarr/issues)

---

[← Troubleshooting](Troubleshooting) | [Home](Home) | [API Reference →](API-Reference)
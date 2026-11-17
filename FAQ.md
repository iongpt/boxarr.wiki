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

Boxarr fetches Box Office Mojo's weekend charts: rank, title, and weekend and total gross. It reads the top 10 of each chart by default (**Box Office Fetch Limit**, up to 30). Boxarr can follow up to 5 of its regional charts at once.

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

- **Logs**: up to about 100MB. `boxarr.log` rotates at 10MB and keeps 5 old files; `error.log` rotates at 10MB and keeps 3
- **Weekly data**: one small JSON file per week in `/config/weekly_pages/`, plus the run history in `/config/history/`
- **Configuration**: a single YAML file

## ⚙️ Configuration Questions

### How do I find my Radarr API key?

1. Open Radarr web interface
2. Go to **Settings → General**
3. Find **Security** section
4. Copy the **API Key** (32 characters)

### What quality profile should I use?

Any profile your Radarr has: after **Test Connection**, the setup page lists them. Boxarr adds films with the **Default Quality Profile**; the optional **Upgrade Quality Profile** is the one a card's upgrade button switches a film to. It depends on your needs:

| Priority | Profile | Use Case |
|----------|---------|----------|
| **Storage** | HD-720p | Limited space |
| **Balanced** | HD-1080p | Most users |
| **Quality** | Remux-1080p | Enthusiasts |
| **Ultimate** | Ultra-HD | 4K displays |

### Can I change settings after initial setup?

Yes, most of them. Open **Settings** in the top menu, make your changes and press **Save Configuration**. A few settings are not on that page and are set only in `/config/local.yaml` or environment variables, for example the log level, the port, the URL base and the scheduler timezone.

### How do I reset to default settings?

1. Stop Boxarr
2. Delete `/config/local.yaml`, the file the setup page saves to. If you also wrote a `/config/config.yaml`, delete or rename it too: Boxarr reads it when there is no `local.yaml`, and the next save starts from it
3. Restart Boxarr
4. Fill in the setup page again (Boxarr opens it until a Radarr API key is saved)

The setup page then starts from the defaults bundled with Boxarr (`config/default.yaml`), which have **Auto-Add Missing Movies** ticked. Environment variables still apply after a reset. See [Settings Files](Configuration-Guide#settings-files).

### Can I track box office for a country other than the US?

Yes. Tick one or more regions under **Box Office Regions** in Setup/Settings, up to 5 (several since v2.2.0). Boxarr fetches each region's Box Office Mojo weekend chart and merges them into one list per week; a film that charts in several regions appears once, and the weekly page has a tab for each region. Grosses are in **US dollars** for every region — Box Office Mojo publishes all of its regional charts in USD — so no conversion is applied. Changing the regions applies to future fetches — use a week's **Regenerate** button to re-fetch an existing week for the regions configured now. See [Box Office Tracking](Box-Office-Tracking#box-office-regions).

### Why does my UK region fail?

Box Office Mojo files the United Kingdom under `GB`, not `UK`. For a code it has no market for, Box Office Mojo returns the US & Canada chart, so since v2.2.0 Boxarr fails that region with "Box Office Mojo has no market 'UK' (did you mean GB?)" instead of storing the wrong chart. The setup page shows such a code as "UK (not in list)" with the same hint. Untick it and tick **United Kingdom**.

## 🎬 Movie Management Questions

### Why aren't movies being matched?

Common reasons:

1. **Title differences** between Box Office Mojo and the titles in your Radarr library. The matcher already ignores case, punctuation and a leading article, and handles a year in brackets and Roman-numeral sequels, so it is a title that differs more, such as "F9: The Fast Saga" for a library's "Fast & Furious 9"
2. **Different IMDb IDs**: when the chart film and a library film both have an IMDb ID and they differ, Boxarr does not match them by title
3. **A library film without an IMDb ID under other words**: since v2.2.1, a chart film with an IMDb ID matches a library film without one only by its whole title, so "F1: The Movie" does not match an "F1" that Radarr lists without an IMDb ID. **Refresh Radarr Status** on the Overview page, or the refresh after the next scheduled update, links it by its TMDB ID

> **Note:** Boxarr first tries to match by **IMDb ID** (extracted from Box Office Mojo release pages) for highest confidence, then falls back to title-based matching.

**Solution**: Press the card's **Add to Radarr** button. If the film is already in Radarr, Boxarr links the card to it instead of adding it again.

### Can I exclude certain genres?

Yes, for auto-add, with the genre filter:

1. Go to **Settings → Automation Settings** and tick **Auto-Add Missing Movies** (its filters appear below it)
2. Tick **Enable Genre Filter**
3. Choose **Blacklist** mode
4. Tick the genres to exclude and press **Save Configuration**

The filter applies to auto-add only. **Add to Radarr** on a card still adds the film.

### How do I add movies to different folders?

Enable Genre-Based Root Folders:

1. **Settings → Advanced Settings** (click the heading to expand it)
2. Tick **Enable Genre-Based Organization**
3. Under **Add New Rule**, select genres and a **Target Folder**, then press **+ Add Rule**
4. Press **Save Configuration**

### Why isn't auto-add working?

Check these settings:

- ✅ **Auto-Add Missing Movies** is ticked
- ✅ **Maximum Movies to Add** wasn't already used up by films higher on the chart
- ✅ Movie is not on the **ignore list**
- ✅ **Language filter** isn't excluding the movie (whitelist mode is fail-closed — a whitelist of names your Radarr never reports blocks everything, and logs a WARNING saying so)
- ✅ **Minimum weekend gross** threshold isn't above the movie's weekend take (with several regions, its best weekend gross in any of them)
- ✅ Box Office Mojo and TMDB agree on the film's IMDb ID (see [below](#why-cant-i-add-a-film-that-is-on-the-chart))
- ✅ Filters aren't too restrictive
- ✅ Root folder is available
- ✅ Radarr connection is working

### Can I add movies from previous weeks?

Yes:
1. Navigate to the week you want
2. Click **"Add to Radarr"** for any movie

There is no add-all button. With **Auto-Add Missing Movies** ticked, fetching a past week with **Update Historical Week** on the **Weeks** page, or pressing a week's **Regenerate** button, auto-adds its missing films, with your filters and limit applied.

### Why can't I add a film that is on the chart?

If **Add to Radarr** answers "TMDB has no film with IMDb id tt… Its lookup for '…' found '…' (…), another film by its IMDb id (tt…), so nothing was added", Box Office Mojo and TMDB disagree on the film's IMDb ID, for example because the film is new and TMDB does not list it yet. Since v2.2.0 Boxarr treats them as different films: the card shows no poster and no Ignore button, auto-add skips the film, and Add to Radarr refuses instead of adding the other film. Add the film in Radarr directly.

If the message says the card's TMDB film has another IMDb ID than the charted film, the stored card still points at the other film. Press **Refresh Radarr Status** on the Overview page, or **Regenerate** on the week, then try again. Weeks stored before v2.2.0 need **Regenerate** once to get these exact-film picks.

### How do I ignore a movie?

Click the **Ignore** button on a movie card, on a weekly page or the Overview page (**Movies** in the top menu). The movie will be added to the ignore list and marked with an **Ignored** badge. Ignored movies are automatically skipped by auto-add.

### What is the ignore list?

The ignore list is a per-movie exclusion list stored locally, in `/config/ignored_movies.json`. Movies on this list:
- Display an **Ignored** badge on the weekly and Overview pages — or disappear from the lists entirely if **Hide ignored movies** is enabled in **Settings → UI Settings** (the Overview page's **Ignored** filter still shows them, and each weekly page gets a **Show N ignored** button)
- Are **skipped by auto-add** during scheduled updates
- Can be un-ignored at any time with the card's **Unignore** button (the Overview page's **Ignored** filter lists the ignored films in your stored weeks), or via the API (`DELETE /api/movies/ignore/{tmdb_id}`)

You can view all ignored movies via `GET /api/movies/ignore`.

## 📅 Scheduling Questions

### When does Boxarr update?

Default: **Wednesday at 11 PM**, New York time (`America/New_York`). The default cron is `0 23 * * 2`; Boxarr numbers the days from Monday=0, so `2` is Wednesday.

To use another timezone, set `TZ` or `boxarr.scheduler.timezone` (see [Scheduler Timezone](Configuration-Guide#scheduler-timezone)). Since v2.2.0 the job fires in that zone; before, it fired in the host's timezone, which is UTC in Docker unless `TZ` is set.

### Can I change the update schedule?

Yes, in **Settings → Update Day** and **Update Time**. Saving applies the new schedule to the running scheduler, with no restart (since v2.2.0). A custom cron goes in `boxarr.scheduler.cron` in `/config/local.yaml`, but the next save from the setup page replaces it with the two fields' values.

### How do I trigger a manual update?

Three ways:
1. **Update Last Week** button on the **Weeks** page
2. **Settings → Scheduler Debug → Trigger Now** (click **Scheduler Debug** to expand it)
3. API call: `POST /api/scheduler/trigger`

Restarting the container does not run an update; it only schedules the next one. To fetch one particular week again, use its **Regenerate** button, or **Update Historical Week** on the Weeks page.

### What happens if an update fails?

- Boxarr logs the error and saves the failed run to the run history (since v2.2.0). **Settings → Scheduler Debug → Last Run** shows "(failed)", with the error on hover
- The stored week is left as it was
- With several regions, a region that fails does not stop the others: they are saved, and the weekly page shows a banner for the failed region (see [When a Region Fails](Box-Office-Tracking#when-a-region-fails))
- To retry, press **Trigger Now** or the week's **Regenerate** button
- Check logs for error details

## 🗂️ Genre Folders Questions

### How do genre folders work?

1. Boxarr gets the movie's genres from TMDB, through Radarr's movie lookup
2. Evaluates your rules from top to bottom, in the order listed under **Active Rules**
3. First matching rule determines folder
4. Falls back to the default root folder if no rule matches, or if the rule's folder is not one of Radarr's root folders

### Can I use multiple genres in one rule?

Yes:
```yaml
- genres: ["Action", "Adventure", "Science Fiction"]
  root_folder: "/movies/action"
```

Any movie with ANY of these genres will match.

### What if a movie has multiple matching genres?

The **first matching rule** (top to bottom) wins. The `priority` number stored with each rule does not change the order:

```yaml
radarr:
  root_folder_config:
    enabled: true
    mappings:
      - genres: ["Horror"]     # checked first
        root_folder: "/scary"
      - genres: ["Comedy"]     # checked second
        root_folder: "/funny"
```

A Horror-Comedy goes to `/scary` (first match).

### Can I test my folder rules?

There is no test button in the web interface. The API answers which folder your saved rules pick for a list of genres:

```bash
curl -X POST http://localhost:8888/api/movies/root-folders/suggest \
  -H 'Content-Type: application/json' -d '["Horror", "Comedy"]'
```

`suggested` is the rule's folder, or `null` when genre folders are off, no rule matches, or the match is the default root folder.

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

### Does Boxarr have a login?

Yes, since v2.4.0, and it is optional. After an upgrade and on a new install, sign-in is **off**, and a banner offers **Set up login** or **Keep it open**. You can turn it on at any time in Settings → Security, or with `BOXARR_AUTH_*` environment variables.

There are two ways to sign in: Boxarr's own login page (Forms), or a reverse proxy that signs people in, such as Authelia or Authentik (External). Scripts and dashboards use an API key. See [Authentication](Authentication).

### Is Boxarr designed for internet exposure?

**Not directly.** Boxarr is built for a home network:
- **Sign-in is optional** - Off until you turn it on. While it is off, anyone who can reach Boxarr can change settings
- **One user** - One username and password, no user management
- **No HTTPS of its own** - Boxarr serves plain HTTP; put a reverse proxy with HTTPS in front
- **Full control access** - Whoever gets in can trigger downloads and change Radarr

⚠️ **Important**: Keep Boxarr on your trusted network, or reach it through a VPN or a reverse proxy with HTTPS, and turn sign-in on.

### How should I access Boxarr remotely?

For remote access, use one of these secure methods:

1. **VPN** (Recommended)
   - Connect to your home network via VPN
   - Access Boxarr as if you were local
   - Most secure option

2. **Reverse Proxy with HTTPS, and Boxarr's sign-in**

   Turn on Boxarr's own sign-in (Settings → Security), and serve Boxarr through a reverse proxy that adds HTTPS:
   ```nginx
   location /boxarr/ {
       proxy_pass http://localhost:8888;
       proxy_set_header Host $host;
       proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
       proxy_set_header X-Forwarded-Proto $scheme;
   }
   ```
   Serving Boxarr under `/boxarr/` also needs `BOXARR_URL_BASE=boxarr`, and the proxy must keep the `/boxarr/` prefix (no URI after the port). See [Reverse Proxy Setup](Reverse-Proxy-Setup).

   If your proxy signs people in itself (Authelia, Authentik), Boxarr can rely on it instead (External). Read [External](Authentication#external) first: where Docker publishes Boxarr's port, the address Boxarr would trust can be everyone's.

3. **SSH Tunnel**
   ```bash
   ssh -L 8888:localhost:8888 your-server
   # Then access via http://localhost:8888
   ```

### What are the security implications?

While sign-in is off (the default after an upgrade):
- ⚠️ **Anyone on your network can access it**
- ⚠️ **They can change all settings**
- ⚠️ **They can trigger movie downloads**
- ⚠️ **They can access your Radarr through it**
- ⚠️ **They can turn sign-in on with their own password** - see [If someone else reached Boxarr first](Authentication#if-someone-else-reached-boxarr-first)

While sign-in is on, a visitor needs the password (or, under External, to come through your proxy), and a script needs the API key. `/api/health` and, unless you switch them to a token, the two chart widgets still answer anyone.

Since v2.1.2, other websites open in your browser can no longer read your Radarr API key or change Boxarr through your browser. This is not a login: with sign-in off, anyone who can reach Boxarr directly can still do everything listed above.

Boxarr has no option to skip sign-in for local addresses: behind Docker every client can look local, and a website you visit could reach Boxarr through DNS rebinding as if it were on your network.

### Are my Radarr credentials safe?

Yes, with caveats:
- Stored locally in `/config/local.yaml` (written with mode 0600)
- Never transmitted to external services
- Only used for Radarr API calls
- Never sent to the browser (since v2.1.2): the setup page shows an empty key field ("Stored - leave blank to keep"), and the API returns `***` instead of the key
- **BUT** while sign-in is off, anyone with Boxarr access can still change settings and use your Radarr through Boxarr

Boxarr's own password (since v2.4.0) is stored only as a scrypt hash, and its API key only as a SHA-256, in `/config/auth.json` (mode 0600). The widget token is kept as it is, so Settings can show its embed URLs.

### I forgot my Boxarr password. How do I get back in?

Set `BOXARR_AUTH_PASSWORD_FILE` to a new password and restart, or run `docker exec boxarr python -m src.main --auth-reset` and restart, or set `BOXARR_AUTH_METHOD=none` and restart. Each has side effects: see [Authentication → Recovery](Authentication#recovery).

### How can I improve security?

1. **Turn sign-in on** - Settings → Security ([Authentication](Authentication))
2. **Network isolation** - Run on isolated VLAN
3. **Firewall rules** - Restrict access to specific IPs
4. **Container restrictions** - Use Docker's security features
5. **Regular updates** - Keep Boxarr updated
6. **Monitor access** - Check logs regularly. Failed sign-ins are logged as `Failed sign-in from <address>`

## 🌐 Network Questions

### Can Boxarr work with remote Radarr?

Yes, as long as:
- Radarr is accessible via network
- Firewall allows connection
- API key is valid

### Does Boxarr need internet access?

Yes, for:
- Fetching box office data from Box Office Mojo
- Checking GitHub for a new Boxarr release

Film details from TMDB come through Radarr's movie lookup, so Radarr needs internet access too. Movie posters are loaded by your browser from their remote image URLs.

Weeks already stored can still be viewed without internet access, but their posters may not load.

### Can I use a proxy?

Yes. Boxarr's HTTP client (httpx) reads the standard proxy variables from the environment:

```bash
HTTP_PROXY=http://proxy:8080
HTTPS_PROXY=http://proxy:8080
```

They apply to Boxarr's Radarr requests too, so if Radarr is on your local network, add its host to `NO_PROXY`.

### Why can't Boxarr connect to Radarr?

Common issues:
1. **Wrong URL** - Include http:// and port
2. **Firewall** - Check rules
3. **Docker networking** - Use container names
4. **API key** - Verify it's correct

## 🎨 UI Questions

### Can I change the theme?

Yes! Boxarr supports **Light**, **Dark**, and **Follow System** (auto) themes. Choose one in **Settings → UI Settings → Theme** and save, or use the ☀️ / 🌙 / 💻 buttons in the top bar, which remember your choice in that browser. The default theme is Light.

> **Note:** If you previously used the legacy "purple" or "blue" theme, it has been automatically migrated to Light.

### Is there a mobile app?

No dedicated app. Use the web interface in your phone's browser; the movie grids adapt to narrow screens.

### Can I customize the dashboard?

Only a little. **Settings → UI Settings** has the **Theme** and **Hide ignored movies**, and **Quality Upgrade Buttons** (under Automation Settings) shows or hides the upgrade button on cards. The Overview page filters by status, year and title, and the Weeks page by year. Card layout and descriptions cannot be changed: `cards_per_row` and `show_descriptions` under `boxarr.ui` are accepted in the settings file but no page uses them.

### How do I export data?

Currently manual via API:
```bash
# A week's chart (top 10: rank, title, weekend and total gross), fetched again from Box Office Mojo
curl http://localhost:8888/api/boxoffice/history/2024/W45 > week45.json

# The last complete weekend's top 10, fetched again and matched with Radarr
curl http://localhost:8888/api/boxoffice/current > current.json

# One region's chart (default: the first configured region)
curl 'http://localhost:8888/api/boxoffice/history/2024/W45?region=FR' > week45-fr.json
```

The data Boxarr stored for each week is also a JSON file, for example `/config/weekly_pages/2024W45.json`.

## 🔧 Troubleshooting Questions

### Where are the logs?

- **Docker**: `docker logs boxarr`
- **File**: `/config/logs/boxarr.log`, with errors also in `/config/logs/error.log`

There is no log viewer in the web interface.

### How do I enable debug logging?

There is no logging setting in the web UI. Use one of these, then restart:

1. **Environment variable**: `BOXARR_LOG_LEVEL=DEBUG` (or `LOG_LEVEL=DEBUG`)
2. **Config file**: `log_level: "DEBUG"` at the top level of `/config/local.yaml`
3. **Command line** (manual install): `python -m src.main --log-level DEBUG`

If more than one is set, the order is `--log-level` > `BOXARR_LOG_LEVEL` > `LOG_LEVEL` > `local.yaml` > INFO. Level names are case-insensitive, and `WARN` is accepted.

### What do the status colors mean?

| Color | Status | Meaning |
|-------|--------|---------|
| 🟢 Green | ✓ Downloaded | In Radarr, with a file |
| 🟠 Orange | 🎬 In Cinemas | In Radarr, no file yet, and Radarr reports it as in cinemas |
| 🔴 Red | ⬇ Missing | In Radarr, not downloaded |
| ⚪ Grey | ➕ Not in Radarr | Not in your Radarr library; the card offers **Add to Radarr** |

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

Stored weeks are kept until you delete them; nothing removes them automatically.

The run history in `/config/history/` is pruned after each scheduled or triggered update: files older than **90 days** are deleted, except each week's latest run. To change that, set `history_retention_days` (7-365) under `boxarr:` → `data:` in `/config/local.yaml`. It is not on the Settings page.

### Can I delete old weeks?

Yes:
1. Open **Weeks** in the top menu
2. Find the week
3. Click its **Delete** button
4. Confirm deletion

### Where is data stored?

- **Configuration**: `/config/local.yaml`, which the setup page writes. A hand-written `/config/config.yaml` is read only while there is no `local.yaml` ([details](Configuration-Guide#settings-files))
- **Weekly data**: `/config/weekly_pages/`
- **Run history**: `/config/history/`
- **Ignore list**: `/config/ignored_movies.json`
- **Sign-in** (since v2.4.0): `/config/auth.json` and `/config/auth-sessions.json` ([details](Authentication#files)). A manual install without `BOXARR_DATA_DIRECTORY` keeps these two in `./config`
- **Logs**: `/config/logs/`

These are the Docker paths. A manual install should set the `BOXARR_DATA_DIRECTORY` environment variable, for example `BOXARR_DATA_DIRECTORY=./config`. Without it, only the logs go to `./config/logs`: the bundled `config/default.yaml` sets the data directory to `/config`, so the settings, weekly data, run history and ignore list go to `/config`. Since v2.2.1 the settings saved there are read back on the next start; earlier versions ignored them.

### Can I backup my data?

Yes, backup the entire `/config` directory (with Docker, the host folder mounted there):
```bash
tar -czf boxarr-backup.tar.gz /config
```

## 🚀 Advanced Questions

### Can I use the API?

Yes, full REST API available:
- Documentation: `http://localhost:8888/api/docs`
- See [API Reference](API-Reference)
- While sign-in is on (v2.4.0+), send Boxarr's API key in the `X-Api-Key` header ([Authentication](Authentication#the-api-key))

### Can I contribute to development?

Yes! We welcome contributions:
1. Fork the repository
2. Create feature branch
3. Submit pull request
4. See [Contributing Guide](Contributing)

### Is there a roadmap?

Planned features and requests are discussed in [GitHub issues](https://github.com/iongpt/boxarr/issues) and [Discussions](https://github.com/iongpt/boxarr/discussions).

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
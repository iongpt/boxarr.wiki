# API Reference

Boxarr exposes a REST API used by the Web UI and for integrations. Endpoints return JSON (or HTML where noted). There is no global {status,data} envelope. Many endpoints answer a failed action with HTTP 200 and `"success": false` plus a `message`, so check the body as well as the status code.

## Overview

- Base URL (default): `http://your-server:8888`
- API prefix: all endpoints are under `/api/...`
- Auth: optional sign-in (since v2.4.0), off until you turn it on. While it is on, send the API key in the `X-Api-Key` header. See [Authentication](#authentication) below
- Interactive docs (Swagger): `http://your-server:8888/api/docs`. While sign-in is on, open it in a signed-in browser (an API key does not open it). The `/api/auth/...` routes are not listed there

Note on reverse proxy and URL base:
- If you set `BOXARR_URL_BASE=boxarr` (or configure a base path), all paths are automatically prefixed. For example, the health endpoint becomes `/boxarr/api/health` and docs `/boxarr/api/docs`.
- Behind a reverse proxy, the [cross-site protection](#cross-site-protection) needs no proxy changes. Boxarr's own pages and the interactive docs mark their requests with an `X-Boxarr-Request` header, which nginx, Traefik and Caddy pass through by default. See [Reverse Proxy Setup](Reverse-Proxy-Setup).

### Cross-site protection

Since v2.1.2, Boxarr refuses changes that a browser sends from another website:

- Every request that is not GET, HEAD or OPTIONS is checked before it reaches the endpoint. If a browser sent it from another site, the answer is **403** with `{"success": false, "message": "Cross-site request blocked: ...", "detail": "..."}`, and the refusal is logged at WARNING.
- **curl, scripts and other server-side callers are not affected.** They send no `Origin` or `Sec-Fetch-Site` header, so the [examples](#examples) below work as before.
- A browser-based client on another origin would have to send `X-Boxarr-Request: 1`, but it cannot: a custom header needs a CORS preflight, and Boxarr answers none. Call the API from a script or a server instead.
- The interactive docs at `/api/docs` add the header themselves, so "Try it out" works.
- Only `GET /api/widget` and `GET /api/widget/json` can be read from other origins (see [Widget](#widget-embeddable)).

### Authentication

Since v2.4.0 Boxarr can ask for a sign-in ([Authentication](Authentication)). While sign-in is off, the default after an upgrade, no endpoint needs a credential, as before.

While sign-in is on, a request gets in with one of these:

- **The API key**, in a header: `X-Api-Key: bxk_EXAMPLE...`, or `Authorization: Bearer bxk_EXAMPLE...`. A key in the URL (`?apikey=`, `?api_key=`) is ignored. A key opens API requests and the widgets, and never `/api/auth/...`.
- **A session cookie**, from a browser signed in at `/login` (Forms).
- **The trusted proxy** (External): a request whose connection comes from a trusted proxy.

These answer without signing in:

- `GET /api/health`, in every state, a locked Boxarr included. A caller that is not signed in gets only `{"status": "healthy"}`.
- The static files.
- `GET /login`, `POST /api/auth/login` and `POST /api/auth/logout`, under Forms.
- `GET /api/widget` and `GET /api/widget/json`, while the widgets are public (the default).

An API request is a GET or HEAD on `/api/...` or `/openapi.json`, or a request with any other method. Every other GET is a page, `/api/docs` and `/api/redoc` included, and the two widgets are their own case. Refusals:

| Situation | Status | `X-Boxarr-Auth` | Answer |
|-----------|--------|-----------------|--------|
| API request with no credential (Forms) | 401 | `login-required` | `{"success": false, "message": "Authentication required. Sign in again.", "detail": "...", "login_url": "/login"}` |
| API key in the URL instead of a header | 401 | `login-required` | `"message": "Authentication required. An API key in the URL is ignored: send it in the X-Api-Key header."` |
| Wrong API key, even next to a session | 401 | `invalid-key` | `"message": "Invalid API key."` |
| A page with no session (Forms) | 302 | | `Location: /login?next=<path and query>` |
| A widget in token mode without its token | 401 | `login-required` or `invalid-token` | The widget's own format (HTML or JSON) |
| An API key on `/api/auth/...` | 403 | | `"message": "API keys cannot manage authentication."` |
| Not through a trusted proxy (External) | 403 | `proxy-required` | JSON for the API, a page for a browser |
| Invalid sign-in settings (locked) | 503 | `locked` | `{"success": false, "message": "Boxarr is locked: ...", "problems": [...]}` |

Every 401 sends `WWW-Authenticate: Bearer realm="Boxarr"`, never Basic, so a browser shows no password prompt. Under External the 401 has no `login_url`.

---

## System

### Health
```http
GET /api/health
```
Response:
```json
{
  "status": "healthy",
  "version": "2.2.0",
  "radarr_configured": true,
  "radarr_connected": true,
  "scheduler_enabled": true
}
```
`radarr_connected` is a cached value (since v2.1.2). A background check asks Radarr, and its answer is reused for 30 seconds, so the value can be up to about 30 seconds old and reads `false` until the first check answers. In exchange, this endpoint answers at once even while Radarr hangs, which keeps the Docker healthcheck healthy.

Since v2.4.0, while sign-in is on, a caller without a session or the API key (or, under External, not through the trusted proxy) gets only `{"status": "healthy"}`. It needs no credential and answers in every state, a locked Boxarr included.

---

## Configuration

### Get Configuration (summary)
```http
GET /api/config
```
Response:
```json
{
  "radarr_url": "http://radarr:7878/",
  "radarr_api_key": "***",
  "radarr_configured": true,
  "scheduler_enabled": true,
  "auto_add": false
}
```
`radarr_api_key` is `"***"` when a key is stored and `""` when none is. The key itself is never returned, by this or any other endpoint.

### Get Root Folder Mapping
```http
GET /api/config/root-folders
```
Response:
```json
{
  "default_root_folder": "/movies",
  "config": {
    "enabled": true,
    "mappings": [
      { "genres": ["Horror"], "root_folder": "/movies/scary", "priority": 0 }
    ]
  }
}
```

### Test Radarr Connection
```http
POST /api/config/test
```
Request:
```json
{ "url": "http://radarr:7878", "api_key": "your-api-key" }
```
A blank (or omitted) `api_key` uses the stored key, but only when `url` is the stored Radarr URL. Case in the scheme and host, a default port and a trailing slash do not count as differences. With any other URL a blank key is refused with 400 and `{"success": false, "message": "Enter the Radarr API key to use a different Radarr URL. ..."}`, so the stored key is never sent to a URL the caller chose. When no key is stored, a blank key is refused with 400 and `"Enter your Radarr API key."`.

Response (success):
```json
{
  "success": true,
  "message": "Connected successfully!",
  "version": "4.7.0",
  "profiles": [{"id": 1, "name": "HD-1080p"}],
  "root_folders": [{"path": "/movies", "freeSpace": 123456789}],
  "languages": ["Afrikaans", "Albanian", "..."]
}
```
If the connection test fails (Radarr unreachable, or a wrong URL or key), the response is `{"success": false, "message": "Could not connect to Radarr. Check URL and API key."}`.

### Save Configuration
```http
POST /api/config/save
```
Request (every field this endpoint takes, apart from the two timeouts below; only `radarr_url` is required):
```json
{
  "radarr_url": "http://radarr:7878",
  "radarr_api_key": "...",
  "radarr_root_folder": "/movies",
  "radarr_quality_profile_default": "HD-1080p",
  "radarr_quality_profile_upgrade": "Ultra-HD",
  "radarr_minimum_availability_enabled": false,
  "radarr_minimum_availability": "announced",
  "radarr_root_folder_config": {
    "enabled": true,
    "mappings": [
      {"genres": ["Horror"], "root_folder": "/movies/scary", "priority": 0}
    ]
  },
  "boxarr_scheduler_enabled": true,
  "boxarr_scheduler_cron": "0 23 * * 2",
  "boxarr_features_auto_add": false,
  "boxarr_features_quality_upgrade": true,
  "boxarr_features_box_office_limit": 10,
  "boxarr_features_box_office_region": ["domestic", "FR", "DE"],
  "boxarr_features_auto_tag_enabled": true,
  "boxarr_features_auto_tag_text": "boxarr",
  "boxarr_features_auto_add_limit": 10,
  "boxarr_features_auto_add_genre_filter_enabled": false,
  "boxarr_features_auto_add_genre_filter_mode": "blacklist",
  "boxarr_features_auto_add_genre_whitelist": [],
  "boxarr_features_auto_add_genre_blacklist": [],
  "boxarr_features_auto_add_rating_filter_enabled": false,
  "boxarr_features_auto_add_rating_whitelist": [],
  "boxarr_features_auto_add_ignore_rereleases": false,
  "boxarr_features_auto_add_language_filter_enabled": false,
  "boxarr_features_auto_add_language_filter_mode": "whitelist",
  "boxarr_features_auto_add_language_whitelist": ["English"],
  "boxarr_features_auto_add_language_blacklist": [],
  "boxarr_features_auto_add_min_gross_enabled": false,
  "boxarr_features_auto_add_min_gross": 0,
  "boxarr_ui_theme": "light",
  "boxarr_ui_hide_ignored": false
}
```
Notes:
- A blank (or omitted) `radarr_api_key` keeps the stored key, under the same rule as [Test Radarr Connection](#test-radarr-connection): only together with the stored `radarr_url`. Any other URL needs the key (400). The saved file keeps the stored key.
- The save tests the Radarr connection first. A save refused for an invalid cron (`Invalid cron expression: ...`) or a failed Radarr connection test (`Cannot save: Radarr connection failed`) answers HTTP 200 with `success: false` and writes nothing.
- Fields left out take the request's defaults (shown in `/api/docs`), not the stored values, except where these notes say otherwise. A `radarr_root_folder_config` left out keeps the stored rules. A blank or omitted `radarr_quality_profile_upgrade` is removed from the file instead, so it falls back to the built-in `Ultra-HD`, not to "no upgrade"; a blank `radarr_minimum_availability` is removed the same way (built-in default `announced`).
- The save merges into `/config/local.yaml` (since v2.1.2). The settings it writes are overwritten; every other key in the file, such as `radarr.search_for_movie`, `boxarr.url_base` or a top-level `log_level`, is kept. Another spelling of a setting the save writes (such as a top-level `radarr_timeout`) is removed, so it cannot override the saved value. A file that cannot be parsed is first backed up to `local.yaml.broken`. When there is no `local.yaml` yet, the save starts from `/config/config.yaml` instead (since v2.2.0), which is never written; see [Settings Files](Configuration-Guide#settings-files).
- `boxarr_features_box_office_region` takes a list of area codes in the order wanted, or a string (`"NL"`, `"domestic,FR,DE"`); `"domestic"` or `""` is US & Canada. 1 to 5 regions. An empty list, more than 5 regions, or a token that is not a two-letter ASCII code (`null` and booleans included) is refused with 422. Omit it to keep the stored regions. While `BOXARR_FEATURES_BOX_OFFICE_REGION` is set, the environment wins over the saved value.
- Since v2.2.0 the save applies the schedule (`boxarr_scheduler_enabled`, `boxarr_scheduler_cron`) to the running scheduler. The cron is checked for syntax only.
- `boxarr_features_auto_add_min_gross` is a weekend gross in **US dollars** (0 – 1e12) and is rounded to whole dollars when saved. Omit it (or send `null`) to carry the stored value over; `boxarr_features_auto_add_min_gross_enabled` is a plain boolean and defaults to `false` when omitted.
- `boxarr_ui_hide_ignored` also carries the stored value over when omitted, so a client must post an explicit `false` to turn it back off.
- `boxoffice_timeout` and `radarr_timeout` (5–600 seconds) behave the same way: omitted means "keep the current value".

Response:
```json
{ "success": true, "message": "Configuration saved successfully!" }
```
If the running scheduler cannot take the new schedule, the file is still saved and the response adds a `warning` (since v2.2.0); a restart applies the schedule:
```json
{
  "success": true,
  "message": "Configuration saved successfully!",
  "warning": "Settings saved, but the automatic update schedule could not be changed while Boxarr is running (...). Restart Boxarr to apply it."
}
```

### Get Language Options
```http
GET /api/config/languages
```
The vocabulary offered by the auto-add language filter. Live names from the configured Radarr instance (`GET /api/v3/language`) take precedence — they are the only values the filter can ever match — merged with a bundled snapshot and whatever is already in your config.

Response:
```json
{
  "languages": ["Afrikaans", "Albanian", "Arabic", "..."],
  "source": "radarr",
  "suggested": ["English"]
}
```
- `source`: `radarr` when the live list was fetched, `builtin` when the bundled snapshot was used (Radarr unreachable or not configured).
- `suggested`: languages suggested for the configured **Box Office Regions**, each region's suggestions in region order and every language once (empty for regions with no suggestions). Suggestions are never written to the config on your behalf.

### Check for Update
```http
GET /api/config/check-update
```
Response (example):
```json
{
  "update_available": false,
  "current_version": "2.2.0",
  "latest_version": "2.2.0",
  "changelog_url": null,
  "release_url": "https://github.com/iongpt/boxarr/releases/tag/v2.2.0",
  "release_name": "v2.2.0",
  "published_at": "2026-11-15T00:00:00Z"
}
```
If the check fails, the response is `{"update_available": false, "error": "..."}`.

---

## Box Office

### Current Week (with Radarr matching when configured)
```http
GET /api/boxoffice/current
GET /api/boxoffice/current?region=FR
```
Both box office endpoints fetch one region's chart live from Box Office Mojo; they do not read the stored, merged week (see [Weeks & Widget](#weeks--widget) for that). `?region=` (since v2.2.0) takes one area code, such as `FR`, or `domestic` for US & Canada. Without it, the first configured region is used. A malformed or non-ASCII code, or one Box Office Mojo has no market for, returns 400. A configured region Box Office Mojo has no market for returns 500.

Response (array):
```json
[
  {
    "rank": 1,
    "title": "Example Movie",
    "weekend_gross": 180000000,
    "total_gross": 180000000,
    "weeks_in_release": 1,
    "is_new_release": true,
    "radarr_id": 123,
    "radarr_status": "released",
    "radarr_has_file": false,
    "match_confidence": 0.96
  }
]
```

### Historical Week
```http
GET /api/boxoffice/history/{year}/W{week}
```
Example:
```
GET /api/boxoffice/history/2024/W45
GET /api/boxoffice/history/2024/W45?region=domestic
```
`?region=` works as for [Current Week](#current-week-with-radarr-matching-when-configured).
Response (array):
```json
[
  { "rank": 1, "title": "Example Movie", "weekend_gross": 100000000, "total_gross": 100000000 }
]
```

---

## Weeks & Widget

### List Available Weeks
```http
GET /api/weeks
```
Response (array of week metadata):
```json
[
  {
    "year": 2024,
    "week": 45,
    "filename": "2024W45.html",
    "date_range": "Nov 04 - Nov 10, 2024",
    "movie_count": 10,
    "matched_count": 6,
    "has_data": true,
    "timestamp_str": "2024-11-10 23:05"
  }
]
```

### Delete a Week’s Files
```http
DELETE /api/weeks/{year}/W{week}/delete
```
Response:
```json
{ "success": true, "message": "Deleted week 2024W45" }
```
When the week has no stored files, the response is `{"success": false, "message": "Week not found"}` (HTTP 200).

### Widget (embeddable)
```http
GET /api/widget            # returns HTML snippet
GET /api/widget/json       # returns JSON data
```
Widget JSON:
```json
{
  "current_week": 45,
  "current_year": 2024,
  "movies": [
    {"rank": 1, "title": "Example", "gross": 100000000, "region": "", "region_tag": "DOM"},
    {"rank": 1, "title": "Exemple", "gross": 2500000, "region": "FR", "region_tag": "FR"}
  ]
}
```
- `region` (since v2.2.0): the region the film's rank and gross are from, its best rank across regions. `""` is US & Canada; `null` for a week stored before v2.2.0.
- `region_tag` (since v2.2.0): only in weeks with several regions, as on the weekly page's rank badges (`DOM` for US & Canada). The HTML widget prints it after the title.

These two routes send `Access-Control-Allow-Origin: *`, so another dashboard can embed them. Since v2.1.2 no other route sends a CORS header.

Since v2.4.0 the widgets can be switched to need a token while sign-in is on (Settings → Security → **Chart widgets**, or `BOXARR_AUTH_WIDGETS=token`). They then answer a request that carries the token, a session or the API key:

```http
GET /api/widget?token=bxw_EXAMPLE...
GET /api/widget/json?token=bxw_EXAMPLE...
```

A missing or wrong token gets a 401 in the route's own format, still with `Access-Control-Allow-Origin: *`, never a redirect. Copy the embed URLs from Settings → Security → **Widgets**. See [Authentication](Authentication#widgets).

---

## Movies

### Get Movie Details
```http
GET /api/movies/{movie_id}
```
Response:
```json
{
  "id": 123,
  "title": "Example Movie",
  "year": 2024,
  "status": "released",
  "has_file": false,
  "quality_profile": 4,
  "monitored": true,
  "overview": "...",
  "runtime": 120,
  "imdb_id": "tt1234567",
  "tmdb_id": 505642
}
```

### Get Status for Multiple Movies
```http
POST /api/movies/status
```
Request:
```json
{ "movie_ids": [123, 456, null] }
```
Response:
```json
{
  "statuses": {
    "123": {
      "id": 123,
      "status": "Downloaded",
      "has_file": true,
      "quality_profile_name": "HD-1080p",
      "status_icon": "✅",
      "status_color": "#48bb78",
      "can_upgrade": false
    }
  }
}
```

### Upgrade Movie Quality
```http
POST /api/movies/{movie_id}/upgrade
```
Response:
```json
{ "success": true, "message": "Quality profile updated successfully", "new_profile": "Ultra-HD" }
```

### Add Movie to Radarr
```http
POST /api/movies/add
```
Request (supports either title or movie_title; optional tmdb_id, imdb_id and year):
```json
{ "title": "Example Movie", "tmdb_id": 505642, "imdb_id": "tt1234567", "year": 2025 }
```
- With `tmdb_id`, that TMDB film is looked up directly.
- Without it, the title search result with `imdb_id` (Box Office Mojo's IMDb ID) is taken; failing that, Radarr's lookup of that IMDb ID; failing that, a result of `year`, else the first result, or a newer one when the first has another IMDb ID (since v2.2.0).
- If `imdb_id` is given and the film found has another IMDb ID, nothing is added (since v2.2.0). The response names both IDs in `error`:
  ```json
  {
    "success": false,
    "message": "Charted film not found on TMDB",
    "error": "TMDB has no film with IMDb id tt1234567. Its lookup for 'Example Movie' found 'Example Movie' (1978), another film by its IMDb id (tt0078346), so nothing was added."
  }
  ```
  With a `tmdb_id` whose film has another IMDb ID, `message` is `"This card shows another film"`.

Response (success):
```json
{ "success": true, "message": "Added 'Example Movie' to Radarr", "movie_id": 789 }
```
A film already in Radarr answers `success: true`, `"Movie already exists in Radarr"` and its `movie_id`. Failures, including "Radarr not configured", answer HTTP 200 with `success: false`, a `message` and usually an `error`.

### Root Folder Helpers
```http
GET  /api/movies/root-folders/available
POST /api/movies/root-folders/suggest
```
Suggest request body:
```json
["Action", "Comedy"]
```
Suggest response:
```json
{ "suggested": "/movies/action", "default": "/movies", "reason": "genre_mapping" }
```

### Ignore List

#### Get Ignored Movies
```http
GET /api/movies/ignore
```
Response:
```json
{
  "ignored": [
    { "tmdb_id": 505642, "title": "Example Movie", "ignored_at": "2026-11-10T21:14:03.512345" }
  ],
  "tmdb_ids": [505642]
}
```

#### Add Movie to Ignore List
```http
POST /api/movies/ignore
```
Request:
```json
{ "tmdb_id": 505642, "title": "Example Movie" }
```
Response:
```json
{ "success": true, "added": true, "message": "'Example Movie' added to ignore list" }
```

#### Remove Movie from Ignore List
```http
DELETE /api/movies/ignore/{tmdb_id}
```
Response:
```json
{ "success": true, "removed": true, "message": "Movie removed from ignore list" }
```

---

## Scheduler

### Status
```http
GET /api/scheduler/status
```
Response (example):
```json
{
  "enabled": true,
  "running": true,
  "cron_expression": "0 23 * * 2",
  "timezone": "America/New_York",
  "next_run_time": "2025-09-10T23:00:00-04:00",
  "time_until_next": { "days": 1, "hours": 3, "minutes": 10, "total_hours": 27.2 },
  "last_run": {
    "timestamp": "2025-09-03T23:00:01",
    "success": true,
    "partial": false,
    "region_status": [],
    "error": null,
    "matched_count": 6,
    "total_count": 10
  },
  "jobs": [ { "id": "box_office_update", "name": "Box Office Update", "next_run_time": "...", "pending": false } ],
  "auto_add_enabled": false
}
```
- `timezone` is the zone the job fires in and `next_run_time` is given in: the configured scheduler timezone, or the host's when that names no known zone. Since v2.2.0 the job really fires in it; before, it fired in the host's timezone.
- `last_run` (since v2.2.0) can be a failed run, with `success: false` and its `error`. `partial` is true when a region failed while another region's chart was still fetched; a run in which no region produced a chart has `success: false` and `partial: false`. With `success: true` the week was still written, without that region's chart or with its stored rows (`error` or `stale` in [Region Status](#region-status)); with `success: false` the run failed, for example because a week stored before v2.2.0 was kept as it was. `region_status` lists each region's [status](#region-status). Runs saved before v2.2.0 read as `success: true`, `partial: false` and an empty `region_status`.

### Trigger Update (manual run)
```http
POST /api/scheduler/trigger
```
Response:
```json
{
  "success": true,
  "message": "Box office update completed",
  "movies_found": 10,
  "movies_added": 2,
  "partial": false,
  "region_status": [
    { "region": "", "name": "US & Canada", "status": "ok", "bom_week": "2026W44", "weekend_start": "2026-10-30", "weekend_end": "2026-11-01", "movies": 10 }
  ]
}
```
- `partial` and `region_status` are new in v2.2.0. When a region failed but the week was written, `success` is true, `partial` is true and the message ends with " with errors: " and the regions' errors.
- When a week stored before v2.2.0 was kept because a region failed, `success` is false, `partial` is true and the message reads "Kept the existing data for ...".
- When no region could be fetched, `success` is false and `message` is the error.

### Reload Scheduler (apply current settings)
```http
POST /api/scheduler/reload
```
Response:
```json
{ "success": true, "message": "Scheduler reloaded with cron: 0 23 * * 2", "next_run": "...", "cron": "0 23 * * 2", "timezone": "America/New_York" }
```
Since v2.2.0 this applies the loaded schedule settings the way a save does: with automatic updates on, it starts a scheduler that is not running and reschedules the job on a new cron or timezone. With them off, it removes the job and answers `success: true`, `next_run: null` and the message "Automatic updates are turned off: nothing is scheduled". It does not re-read `/config/local.yaml`.

### History
```http
GET /api/scheduler/history
```
Response:
```json
{
  "runs": [
    {
      "timestamp": "2025-09-03T23:00:01",
      "week": "2025W35",
      "success": true,
      "movies_found": 10,
      "movies_added": 2,
      "error": null,
      "partial": false,
      "region_status": []
    }
  ]
}
```
Since v2.2.0 this lists the 20 newest runs (each week's `_latest` copy no longer takes a slot), reports successful runs as successful, includes failed runs, and adds `error`, `partial` and `region_status` as in [Status](#status).

### Update a Specific Historical Week
```http
POST /api/scheduler/update-week
```
Request:
```json
{ "year": 2024, "week": 45 }
```
Response:
```json
{ "success": true, "message": "Updated week 2024W45", "movies_found": 10, "movies_added": 1, "partial": false, "region_status": [ ... ] }
```
Every configured region is fetched (since v2.2.0). A year before 2000 or after the current one, or a week outside 1–53, returns 400. Other answers:
- Another update is running: `success: false`, `"Another update is in progress, please retry shortly"`.
- A region failed but the week was written: `success: true`, `partial: true`, and the message names the regions, for example `"Updated week 2024W45; FR failed"`.
- A week stored before v2.2.0 was kept because a region failed: `success: false`, `partial: true`, `"Kept the existing data for 2024W45; FR failed"`.
- None of several regions had a chart that weekend (or one region's chart was empty): `success: false`, `"No data found for week 2024W45"`.
- No region could be fetched: HTTP 500. With one region the body is `{"detail": "..."}` as before; with several it also carries `success: false`, `partial: false` and `region_status`.

### Region Status

`region_status` (in `/trigger`, `/update-week`, `/status` `last_run` and `/history`, since v2.2.0) has one entry per configured region, in configured order:

```json
{
  "region": "FR",
  "name": "France",
  "status": "stale",
  "bom_week": "2026W44",
  "weekend_start": "2026-11-04",
  "weekend_end": "2026-11-08",
  "movies": 10,
  "error": "...",
  "carried_from": "2026-11-11T23:00:12"
}
```
- `region`: the area code, `""` for US & Canada. `name`: the name the pages use.
- `status`: `ok`, `no_data` (Box Office Mojo has no chart that weekend; not a failure), `error` (the region could not be fetched; its films are missing from the week) or `stale` (it could not be fetched, and its rows from the stored week were kept).
- `bom_week`, `weekend_start`, `weekend_end`: the Box Office Mojo weekend the chart covers.
- `error`: only for `error` and `stale`. `carried_from`: for `stale`, when the kept rows were fetched.

---

## Admin

### Check Missing Metadata
```http
GET /api/admin/check-missing-metadata
```
Response:
```json
{
  "has_issues": true,
  "total_weeks": 40,
  "weeks_with_issues": 5,
  "total_movies": 400,
  "unique_movies_missing_data": 8,
  "movies_missing_data": 12,
  "sample_movies": ["Example A", "Example B"]
}
```

### Repair Missing Metadata (SSE stream)
```http
POST /api/admin/repair-missing-metadata
```
Request:
```json
{ "dry_run": false, "rate_limit_delay": 250 }
```
`rate_limit_delay` is in milliseconds. With `dry_run: true` nothing is written; when entries need repair, the `complete` event reports `would_fix_movies` (a count) and `movies_found` (the titles found on TMDB). When nothing needs repair, the stream ends with a `complete` event saying `"No movies need repair"`, with `fixed_movies: 0` and `updated_weeks: 0`, dry run or not.

Server-Sent Events: the response is a text/event-stream; each event line starts with `data: { ... }\n\n` and includes stages like `scanning`, `fetching`, `updating`, and `complete`. A failure, such as Radarr not being configured, sends `{"error": "..."}`.

Since v2.2.0, for entries that store Box Office Mojo's IMDb ID (weeks built by v2.2.0 or later), the repair picks the TMDB film by that IMDb ID and does not store a film with another one.

---

## Sign-in and Security

Since v2.4.0. These routes serve the login page and Settings → Security. See [Authentication](Authentication) for what each setting does.

Shared rules:

- Bodies are JSON. Nothing that was sent is echoed back, and every answer has `Cache-Control: no-store`.
- They are not listed in the interactive docs.
- An API key never opens them: 403 `API keys cannot manage authentication.`
- Under Forms, every route but login and logout needs a signed-in browser. Under External, the request must come through a trusted proxy. While sign-in is off, anyone who can reach Boxarr can call them.
- While sign-in is on, a change needs `current_password` (under External, only once a password is set). A wrong one answers 403 `The current password is not correct.`, and counts toward the sign-in throttle.
- A refusal is `{"success": false, "message": "...", "field": "..."}`. `field` names the setting at fault, when there is one. A 429 adds `retry_after` and a `Retry-After` header.

### Sign In
```http
POST /api/auth/login
```
Request:
```json
{ "username": "owner", "password": "not-a-real-password", "remember": true, "next": "/overview" }
```
- `remember`: "Keep me signed in". Optional, `false` when left out (the login page ticks it by default).
- `next`: where to go afterwards. Optional, `/` by default. A target outside Boxarr becomes `/`.
- At most 4 KiB.

Response (200, with the session cookie in `Set-Cookie`):
```json
{ "success": true, "redirect": "/overview", "cookie": { "path": "/", "secure": false } }
```
`redirect` and `cookie.path` include the URL base. Refusals:

| Status | Message |
|--------|---------|
| 400 | `Send the username and password as a JSON object.` |
| 401 | `Invalid username or password` |
| 409 | `Sign-in is not enabled: authentication is off.`, or under External `Your reverse proxy signs people in (External): Boxarr has no sign-in of its own.` |
| 429 | `Too many attempts, try again in N s`, or `Boxarr is busy checking other sign-ins. Try again in a moment.` |

### Sign Out
```http
POST /api/auth/logout
```
No body, and no session needed. Ends this browser's session, if it has one, and expires its cookie. Answers 200: `{"success": true, "redirect": "/login"}` under Forms, `{"success": true, "redirect": "/"}` while sign-in is off or, through the trusted proxy, under External.

### Session Check
```http
GET /api/auth/session
```
Response:
```json
{ "authenticated": true, "method": "forms", "username": "owner" }
```
Without a session: `{"authenticated": false, "method": "unset"}`. `method` is `unset` (no choice saved yet), `none`, `forms` or `external`. Under Forms, a request without a session gets the 401 instead.

### Security Status
```http
GET /api/auth/status
GET /api/auth/settings
```
Both answer the same: what Settings → Security shows. Never a password hash, a key or a session token. Shortened example, Forms, signed in:
```json
{
  "method": "forms",
  "in_effect": true,
  "principal": "session",
  "signed_in_as": "owner",
  "stored_method": "forms",
  "auth_file": "/config/auth.json",
  "banner": null,
  "keep_open_allowed": false,
  "needs_current_password": true,
  "settings": {
    "method": { "value": "forms", "variable": null, "locked": false },
    "username": { "value": "owner", "source": "file", "variable": null },
    "password": { "set": true, "variable": null },
    "trusted_proxies": { "value": [], "source": "default", "variable": null },
    "cookie_secure": { "value": "auto", "source": "file", "variable": null },
    "session_hours": { "value": 24, "source": "file", "variable": null },
    "remember_days": { "value": 90, "source": "file", "variable": null },
    "widgets": { "value": "public", "source": "file", "variable": null }
  },
  "api_key": { "set": true, "source": "file", "variable": null, "hint": "AbCd", "created": "2026-11-17T09:00:00Z" },
  "sessions": 1,
  "limits": { "password_min_chars": 12, "session_hours": [1, 168], "remember_days": [0, 90] },
  "request": {
    "peer": "172.20.0.5",
    "peer_trusted": true,
    "client": "192.168.1.20",
    "scheme": "https",
    "proxy": "172.20.0.5",
    "forwarded_headers": ["X-Forwarded-For", "X-Forwarded-Proto"],
    "summary": "This request: from 192.168.1.20 via trusted proxy 172.20.0.5 (https).",
    "warning": null
  },
  "external": { "request_trusted": true, "note": "..." },
  "widget_embed": { "mode": "public", "token_set": false, "token_variable": null, "paths": { "html": "/api/widget", "json": "/api/widget/json" } }
}
```
- `method`: `unset`, `none`, `forms` or `external`. `principal` is how this request got in: `open` (sign-in off), `session` or `proxy`.
- `source` is `env` (set by the named `variable`, read-only), `file` (`auth.json`) or `default`.
- `sessions`: the active sign-ins, under Forms only.
- `request`: where this request came from, as sign-in sees it. `warning` says when an untrusted address sends `X-Forwarded-For` or `X-Forwarded-Proto`, and names it.
- `external` and `widget_embed` appear only while sign-in is on. `widget_embed.paths` holds the embed URLs, with the widget token in token mode, for a signed-in browser or a request through the trusted proxy.

### Save Security Settings
```http
POST /api/auth/settings
```
Every field is optional. At most 16 KiB; an unknown field is refused.

| Field | Value |
|-------|-------|
| `method` | `forms`, `external` or `none` |
| `username` | 1 to 64 characters |
| `new_password`, `confirm_password` | The new password twice: at least 12 characters, not the username |
| `current_password` | Needed while sign-in is on (under External, once a password is set) |
| `widgets` | `public` or `token` |
| `trusted_proxies` | A list of addresses or networks, or one string separated by commas or spaces. At most 32. An entry with an IPv6 zone (`fe80::1%eth0`) is refused: `Trusted proxies: entry 1 has a zone (%), which no proxy needs.` |
| `cookie_secure` | `auto`, `always` or `never` |
| `session_hours` | 1 to 168 |
| `remember_days` | 0 to 90 |

What a save does depends on the state:

- **Sign-in off, `method: "forms"` with a username and a new password:** turns sign-in on. `auth.json` starts over, an API key is made (unless a variable sets one), and this browser is signed in. The other fields may come along.
- **Sign-in off, anything else:** only `method: "none"` can be saved. `external`, `trusted_proxies`, `cookie_secure`, `session_hours`, `remember_days` and `widgets` are refused.
- **Sign-in on:** a new username or password signs every other browser out, and this one gets a new cookie. Under External no one is signed out, and the message is `Saved. Settings → Security asks for the new password from now on.` for a new password, `Security settings saved.` for a new username alone. `method: "none"` turns sign-in off, clears the username, password, API key, widget token and settings, and ends every session. A switch to `external` needs trusted proxies, and is refused unless this request came through one of them.
- **Under `BOXARR_AUTH_METHOD=none`:** `forms` or `none`, a username and a password are saved without `current_password`, and apply once the variable is removed. New credentials start `auth.json` over, and no API key is made.
- A field that a `BOXARR_AUTH_*` variable sets is refused: `The username is set by BOXARR_AUTH_USERNAME: change it there and restart Boxarr.`
- A switch from External to `forms` while a password variable is set without `BOXARR_AUTH_METHOD` is refused (400, field `method`): `BOXARR_AUTH_PASSWORD_FILE is set: to use Boxarr's own sign-in with it, set BOXARR_AUTH_METHOD=forms and restart Boxarr.` The message names the variable that is set.

Response (200), turning sign-in on:
```json
{
  "success": true,
  "method": "forms",
  "message": "Sign-in is on, and this browser is signed in.",
  "warnings": [],
  "signed_in": true,
  "cookie": { "path": "/", "secure": false },
  "api_key": "bxk_EXAMPLE...",
  "api_key_hint": "AbCd",
  "api_key_note": "Copy it now: it will not be shown again. Send it in the X-Api-Key header, and update it wherever Boxarr's API key is used: Homepage, Home Assistant, scripts."
}
```
`cookie` is there only when `signed_in` is true, and the `api_key` fields only when a key was made. `warnings` lists broad trusted-proxy networks. Refusals:

| Status | When |
|--------|------|
| 400 | A field is invalid or set by a variable, a switch to `forms` is made while a password variable is set without `BOXARR_AUTH_METHOD`, the current password is missing (`Enter your current password.`), the save would shut this browser out (External from an untrusted address, or a Secure cookie on **Always** from a page on plain http), or it would lock Boxarr (`That would lock Boxarr: ...`) |
| 403 | A wrong current password, or no session (`Sign in to change the security settings.`), or under External not through the proxy |
| 409 | `The security settings changed while this was being saved. Reload the page and try again.` |
| 413 | `The request is too large.` |
| 429 | Too many wrong passwords, or busy |
| 500 | `auth.json` could not be written: nothing was changed |

### API Key
```http
POST /api/auth/api-key       # create, or replace the key
DELETE /api/auth/api-key     # revoke it
```
Request (while sign-in is on):
```json
{ "current_password": "not-a-real-password" }
```
Response to POST (200). The key is in this answer only:
```json
{
  "success": true,
  "message": "API key created.",
  "api_key": "bxk_EXAMPLE...",
  "api_key_hint": "AbCd",
  "api_key_created": "2026-11-17T09:00:00Z",
  "api_key_note": "Copy it now: it will not be shown again. ..."
}
```
When a key existed, the message is `A new API key replaces the old one, which no longer works.` DELETE answers `{"success": true, "message": "API key revoked. Anything that still sends it is refused."}`, or `"There is no API key."`.

Refusals: 409 `Sign-in is off. Turn it on in Settings → Security first.`; 400 `The API key is set by BOXARR_AUTH_API_KEY: change it there and restart Boxarr.` (or `_FILE`); 400 `Send only the current password.`; 403 for a wrong password.

### Widget Token
```http
POST /api/auth/widget-token
```
Makes the widget token, or a new one: the old one stops working at once. Request: `{"current_password": "..."}`. Response (200):
```json
{
  "success": true,
  "message": "Widget token created.",
  "embed": {
    "html": "/api/widget?token=bxw_EXAMPLE...",
    "json": "/api/widget/json?token=bxw_EXAMPLE..."
  }
}
```
The embed paths include the URL base. Refusals: 409 `Sign-in is off. Turn it on in Settings → Security first.`; 409 `The widgets are public, so they need no token. Switch them to token first.`; 400 when `BOXARR_AUTH_WIDGET_TOKEN` sets it.

### Sign Out Everywhere
```http
POST /api/auth/sessions/revoke-all
```
Forms only. Request: `{"current_password": "..."}`. Ends every session; the caller gets a new one. Response (200, with a new cookie):
```json
{
  "success": true,
  "message": "Every other browser and device was signed out.",
  "signed_out": 2,
  "signed_in": true,
  "cookie": { "path": "/", "secure": false }
}
```
Under External it answers 409 (`... Boxarr keeps no sign-ins of its own to end. Sign out in your proxy instead.`), and while sign-in is off 409 `Sign-in is off. ...`.

### Keep It Open
```http
POST /api/auth/keep-open
```
The banner's **Keep it open**. No body. Saves `method: none` while no choice has been saved yet. Response (200):
```json
{ "success": true, "method": "none", "message": "Boxarr stays open. You can turn sign-in on at any time in Settings → Security." }
```
Once a choice is saved: 409 `A choice is already saved. Change it in Settings → Security instead.`

---

## Examples

```bash
# Health
curl http://localhost:8888/api/health | jq .

# Current box office (array)
curl http://localhost:8888/api/boxoffice/current | jq .

# Trigger an update
curl -X POST http://localhost:8888/api/scheduler/trigger | jq .

# Test Radarr connection
curl -X POST http://localhost:8888/api/config/test \
  -H "Content-Type: application/json" \
  -d '{"url":"http://radarr:7878","api_key":"YOUR_KEY"}' | jq .

# While sign-in is on (v2.4.0+), send Boxarr's API key with every call
curl -H "X-Api-Key: bxk_EXAMPLE..." http://localhost:8888/api/boxoffice/current | jq .
```

---

[← FAQ](FAQ) | [Home](Home)


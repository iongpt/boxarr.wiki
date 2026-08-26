# API Reference

Boxarr exposes a REST API used by the Web UI and for integrations. Endpoints return JSON (or HTML where noted) and use standard HTTP status codes. There is no global {status,data} envelope.

## Overview

- Base URL (default): `http://your-server:8888`
- API prefix: all endpoints are under `/api/...`
- Auth: none (as of now)
- Interactive docs (Swagger): `http://your-server:8888/api/docs`

Note on reverse proxy and URL base:
- If you set `BOXARR_URL_BASE=boxarr` (or configure a base path), all paths are automatically prefixed. For example, the health endpoint becomes `/boxarr/api/health` and docs `/boxarr/api/docs`.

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
  "version": "2.0.0",
  "radarr_configured": true,
  "radarr_connected": true,
  "scheduler_enabled": true
}
```

---

## Configuration

### Get Configuration (summary)
```http
GET /api/config
```
Response:
```json
{
  "radarr_url": "http://radarr:7878",
  "radarr_api_key": "***",
  "radarr_configured": true,
  "scheduler_enabled": true,
  "auto_add": false
}
```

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
Response (success):
```json
{
  "success": true,
  "message": "Connected successfully!",
  "version": "4.7.0",
  "profiles": [{"id": 1, "name": "HD-1080p"}],
  "root_folders": [{"path": "/movies", "freeSpace": 123456789}]
}
```

### Save Configuration
```http
POST /api/config/save
```
Selected fields (full set supported by the app’s settings):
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
- `boxarr_features_auto_add_min_gross` is a weekend gross in **US dollars** (0 – 1e12) and is rounded to whole dollars when saved. Omit it (or send `null`) to carry the stored value over; `boxarr_features_auto_add_min_gross_enabled` is a plain boolean and defaults to `false` when omitted.
- `boxarr_ui_hide_ignored` also carries the stored value over when omitted, so a client must post an explicit `false` to turn it back off.
- `boxoffice_timeout` and `radarr_timeout` (5–600 seconds) behave the same way: omitted means "keep the current value".

Response:
```json
{ "success": true, "message": "Configuration saved successfully!" }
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
- `suggested`: languages suggested for the currently selected **Box Office Region** (empty for a region with no suggestions). Suggestions are never written to the config on your behalf.

### Check for Update
```http
GET /api/config/check-update
```
Response (example):
```json
{
  "update_available": false,
  "current_version": "2.0.0",
  "latest_version": "2.0.0",
  "changelog_url": null,
  "release_url": "https://github.com/iongpt/boxarr/releases/tag/v2.0.0",
  "release_name": "v2.0.0",
  "published_at": "2025-08-30T00:00:00Z"
}
```

---

## Box Office

### Current Week (with Radarr matching when configured)
```http
GET /api/boxoffice/current
```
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
```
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
  "movies": [ {"rank": 1, "title": "Example", "gross": 100000000} ]
}
```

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
Request (supports either title or movie_title; optional tmdb_id):
```json
{ "title": "Example Movie", "tmdb_id": 505642 }
```
Response (success):
```json
{ "success": true, "message": "Added 'Example Movie' to Radarr", "movie_id": 789 }
```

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
    { "tmdb_id": 505642, "title": "Example Movie" }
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
  "next_run_time": "2025-09-09T23:00:00-04:00",
  "time_until_next": { "days": 1, "hours": 3, "minutes": 10, "total_hours": 27.2 },
  "last_run": { "timestamp": "2025-09-03T23:00:01-04:00", "success": true, "matched_count": 6, "total_count": 10 },
  "jobs": [ { "id": "box_office_update", "name": "Box Office Update", "next_run_time": "...", "pending": false } ],
  "auto_add_enabled": false
}
```

### Trigger Update (manual run)
```http
POST /api/scheduler/trigger
```
Response:
```json
{ "success": true, "message": "Box office update completed", "movies_found": 10, "movies_added": 2 }
```

### Reload Scheduler (apply current cron)
```http
POST /api/scheduler/reload
```
Response:
```json
{ "success": true, "message": "Scheduler reloaded with cron: 0 23 * * 2", "next_run": "...", "cron": "0 23 * * 2" }
```

### History
```http
GET /api/scheduler/history
```
Response:
```json
{ "runs": [ { "timestamp": "2025-09-03T23:00:01Z", "week": "202435", "success": true, "movies_found": 10, "movies_added": 2 } ] }
```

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
{ "success": true, "message": "Updated week 2024W45", "movies_found": 10, "movies_added": 1 }
```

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
Server-Sent Events: the response is a text/event-stream; each event line starts with `data: { ... }\n\n` and includes stages like `scanning`, `fetching`, `updating`, and `complete`.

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
```

---

[← FAQ](FAQ) | [Home](Home)


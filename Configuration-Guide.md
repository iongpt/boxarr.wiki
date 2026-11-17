# Configuration Guide

Reference for Boxarr's settings page, `http://your-server:8888/setup` (the **Settings** link in the navigation bar; `/settings` redirects there), and for the settings that are only in the settings file or the environment.

![Boxarr Settings Page](screenshots/setup.png)

## Radarr Connection

The first section establishes the connection to your Radarr instance.

### Radarr URL
- **Field**: URL input for your Radarr server address
- **Format**: `http://[host]:[port]` or `https://[host]:[port]`
- **Examples**: 
  - `http://192.168.1.100:7878`
  - `https://radarr.mydomain.com`
  - `http://radarr:7878` (Docker network)
- **Note**: Include the protocol (http/https), and the port unless Radarr is reached on the protocol's default port

### Radarr API Key
- **Field**: Password input for authentication token
- **Location in Radarr**: Settings → General → Security → API Key
- **Format**: 32-character alphanumeric string
- **Security**: Keep this key secret and secure
- **Once saved**: The key is never sent back to the browser (since v2.1.2). The field stays empty and reads "Stored - leave blank to keep"; left blank, Test Connection and Save use the stored key, but only with the stored Radarr URL. Type the key again to change it or to use a different Radarr URL.

### Radarr Timeout
- **Setting**: `radarr_timeout` (env `RADARR_TIMEOUT`) — configuration/environment only, there is no input for it on the setup page
- **Default**: 120 seconds
- **Range**: 5–600 seconds
- **Purpose**: HTTP timeout for Radarr API requests
- **Connecting**: Since v2.1.2, connecting to Radarr gives up after at most 10 seconds (sooner if `radarr_timeout` is lower). This setting still limits how long Boxarr waits for Radarr's answer.
- **When to increase**: Slow networks, large libraries, or Radarr running on low-power hardware
- **Note**: Preserved across configuration saves (along with the Box Office timeout)

### Test Connection Button
- **Purpose**: Verify the Radarr connection and load Radarr's root folders and quality profiles
- **Success**: "✓ Connected successfully!" appears under the button, the **Radarr Settings** section appears with the root folder and quality profile dropdowns filled in, and **Save Configuration** is enabled
- **Failure**: "✗" and the reason appear under the button, such as Radarr's answer, an HTTP error or a network failure, and **Save Configuration** is disabled. Check the URL (protocol and port) and the API key. Before v2.2.1 the page showed no text
- **New setup**: **Save Configuration** is disabled until a test succeeds
- **Existing setup**: The test runs by itself when the page opens
- **After editing the URL or the key**: **Save Configuration** is disabled and the **Radarr Settings** section is hidden until the next successful test

## Quality Settings

Configure how movies are added to your library. On the page this section is titled **Radarr Settings**; on a new setup it appears after a successful **Test Connection**.

### Root Folder
- **Field**: Dropdown selector
- **Options**: Populated from Radarr's configured root folders by **Test Connection**
- **Purpose**: Default storage location for new movies
- **Example**: `/movies`, `/media/movies`, `/mnt/storage/movies`
- **Note**: Can be overridden by genre-based folders (see below)

### Default Quality Profile
- **Field**: Dropdown selector
- **Options**: Populated from Radarr's quality profiles
- **Purpose**: Quality profile used when Boxarr adds a movie, automatically or with **Add to Radarr**
- **Typical names** (the list is whatever profiles your Radarr has):
  - `HD-1080p` - Standard high definition
  - `HD-720p` - Lower quality, smaller files
  - `Ultra-HD` - 4K quality
- **Recommendation**: Choose based on storage capacity and bandwidth

### Upgrade Quality Profile (Optional)
- **Field**: Dropdown selector
- **Default**: Ultra-HD (also used when the dropdown is left at "Select upgrade quality...")
- **Purpose**: Profile used when manually upgrading a movie's quality
- **Usage**: Applied by the **Upgrade to Ultra-HD** button on weekly-page and Overview cards (see [Quality Upgrade Buttons](#quality-upgrade-buttons))
- **Best Practice**: Set higher than default profile

### Minimum Availability (Optional)
- **Field**: Checkbox ("Set minimum availability") + dropdown selector
- **Default**: Disabled
- **Options**: Announced, In Cinemas, Released (saved as `announced`, `inCinemas`, `released`)
- **Purpose**: Set the minimum availability status when adding movies to Radarr
- **When disabled**: Boxarr does not set a minimum availability on the movies it adds
- **Use Case**: Set to `released` to only search for movies after their physical/digital release

## Automation Settings

Control automatic movie additions and scheduling.

### Enable Automatic Updates
- **Field**: Checkbox ("Automatically fetch new box office data")
- **Setting**: `boxarr.scheduler.enabled`
- **Default**: Checked
- **Purpose**: Run the update on the schedule set by Update Day and Update Time. Adding movies to Radarr is the separate **Auto-Add Missing Movies** setting
- **Applies at once**: Turning it on or off takes effect when you save, with no restart (since v2.2.0). With it off, **Trigger Now** still works

### Update Day and Update Time
- **Fields**: Two dropdowns, shown while **Enable Automatic Updates** is checked. **Update Day** offers Monday to Sunday; **Update Time** offers 10:00 PM, 11:00 PM and 12:00 AM to 3:00 AM
- **Setting**: Both are saved as one cron expression, `boxarr.scheduler.cron` (env `BOXARR_SCHEDULER_CRON`)
- **Default**: `0 23 * * 2`, which is **Wednesday** at 11:00 PM. Boxarr reads the cron with APScheduler, which numbers the days from Monday=0 to Sunday=6 (crontab starts at Sunday=0), so `2` is Wednesday
- **Purpose**: When the automatic update runs. It fetches the most recent complete weekend, as of the date in the scheduler timezone
- **Timezone**: The [scheduler timezone](#scheduler-timezone), America/New_York unless you set one (since v2.2.0; before, the job fired in the host's timezone)
- **Applies at once**: Saving applies the new day, time or on/off state to the running scheduler, with no restart (since v2.2.0)
- **Note**: Saving the setup page writes the cron from these two fields, so a custom cron in `local.yaml` is replaced by them

### Scheduler Timezone
- **Setting**: `boxarr.scheduler.timezone` in `local.yaml` (env `BOXARR_SCHEDULER_TIMEZONE`, or `TZ`) — there is no input for it on the setup page
- **Default**: `America/New_York`
- **Order**: `BOXARR_SCHEDULER_TIMEZONE` > `TZ` > `boxarr.scheduler.timezone` > `America/New_York`. A blank `TZ` counts as unset. If your container sets `TZ`, as the Docker examples do, that zone is used and the file's value is not
- **Forms**: An IANA zone name such as `Europe/Berlin`. The forms `TZ` accepts, `:Europe/Berlin` and `/usr/share/zoneinfo/Europe/Berlin`, work too
- **Unknown name**: A name Boxarr does not know means the host's timezone (UTC when that is unknown too), with a warning in the log
- **Check**: **Scheduler Debug → Timezone**, or `timezone` in `GET /api/scheduler/status`, shows the zone the job fires in
- **Daylight saving**: A schedule close to a daylight-saving change can skip a week or run twice that weekend. This comes from APScheduler 3.x. Examples: Monday 00:00 (`0 0 * * 0`) or Sunday 01:00 (`0 1 * * 6`) in New York, Monday 00:00 in London, Sunday 02:00 (`0 2 * * 6`) in Berlin. The default Wednesday 23:00 is not affected
- **Note**: Restart Boxarr after changing the file or the environment

### Auto-Add Missing Movies
- **Field**: Checkbox
- **Setting**: `boxarr.features.auto_add`
- **Default**: Checked on a new install: the bundled `config/default.yaml`, which Boxarr reads while there is no settings file yet (see [Settings Files](#settings-files)), turns it on
- **Purpose**: Automatically add movies not in your library
- **Applies to**: Every update: the scheduled run, **Trigger Now** and **Update Last Week**, and a week fetched with **Update Week** or **Regenerate**. It does not depend on **Enable Automatic Updates**
- **Options**: The auto-add options below, from **Maximum Movies to Add** through **Minimum Weekend Gross**, are shown only while this box is checked
- **Caution**: Can add many movies if not filtered

## Filter Settings

On the page, these settings are part of the **Automation Settings** section (Box Office Timeout has no input). The fetch limit and the regions decide which charts are read; the options from [Maximum Movies to Auto-Add](#maximum-movies-to-auto-add) through [Minimum Weekend Gross](#minimum-weekend-gross), and Auto-Tag, control which movies are automatically added and how.

### Box Office Fetch Limit
- **Field**: Dropdown ("Box Office Fetch Limit (per region)")
- **Setting**: `boxarr.features.box_office_limit`
- **Default**: 10
- **Range**: The dropdown offers 5, 10, 15, 20, 25 or 30; the setting in `local.yaml` accepts 1–30
- **Purpose**: Number of movies to fetch from **each** region's Box Office Mojo chart every week (per region since v2.2.0): with 10 and 3 regions, up to 30 chart rows are read
- **Note**: This controls the movies the weekly pages list, not just the ones that can be auto-added

### Box Office Regions
- **Field**: Searchable checkbox list ("Box Office Regions"). Search by name, area code, or a common name such as `uk`, `usa` or `holland`. The regions you selected are listed first, in your order, and the status line reads "N of 5 selected"
- **Setting**: `boxarr.features.box_office_region` (env `BOXARR_FEATURES_BOX_OFFICE_REGION`)
- **Default**: US & Canada (domestic)
- **Range**: 1 to **5** regions (several since v2.2.0). The setup page and the save API refuse none or more than 5. A longer list in the file or the environment is cut to the first 5, with a warning in the log
- **Purpose**: Which Box Office Mojo weekend charts to fetch. Each region's chart is fetched on its own and the films are merged into one list per week, which the weekly page can also show region by region (see [Box Office Tracking](Box-Office-Tracking#box-office-regions))
- **Currency**: Box Office Mojo reports **every** regional chart in **US dollars**, so grosses stay comparable across regions and Boxarr applies no conversion.
- **Note**: Changing the regions affects future fetches. Weeks already fetched keep the data they were fetched with — use a week's **Regenerate** button to re-fetch it with the regions configured now.

The setting takes one Box Office Mojo area code, several codes separated by commas, or a list, in the order you want them. `domestic` stands for US & Canada:

| Form | Example | Tracks |
|------|---------|--------|
| One code | `NL` | the Netherlands |
| Comma-separated | `domestic,FR,DE` | US & Canada, then France, then Germany |
| List (JSON in the environment) | `["NL","DE"]` | the Netherlands, then Germany |

In `/config/local.yaml`, as a YAML list:

```yaml
boxarr:
  features:
    box_office_region:
      - domestic
      - FR
      - DE
```

- **Environment**: `BOXARR_FEATURES_BOX_OFFICE_REGION` takes the same forms (`NL`, `domestic,FR,DE` or `["NL","DE"]`). While it is set, it overrides `local.yaml`, and the setup page shows the picker locked with a note.
- **Norway**: YAML reads an unquoted `NO` as `false`; Boxarr still takes it as Norway.
- **Unknown codes**: A code must be two ASCII letters. A two-letter code that is not in Boxarr's list is kept, and the picker shows it checked as "UK (not in list)". For `UK` it adds "did you mean GB?": Box Office Mojo files the United Kingdom under `GB`. A code Box Office Mojo has no market for fails that region on every run.

### Box Office Timeout
- **Setting**: `boxoffice_timeout` (env `BOXOFFICE_TIMEOUT`) — configuration/environment only, there is no input for it on the setup page
- **Default**: 120 seconds
- **Range**: 5–600 seconds
- **Purpose**: HTTP timeout for requests to Box Office Mojo
- **Retries**: A fetch that times out or cannot connect is attempted up to 3 times, with a 2s then 4s backoff between attempts, before failing. An error response from Box Office Mojo is not retried
- **When to increase**: Slow networks or when Box Office Mojo is responding slowly
- **Note**: Preserved across configuration saves (along with the Radarr timeout)

### Maximum Movies to Auto-Add
- **Field**: Dropdown ("Maximum Movies to Add")
- **Setting**: `boxarr.features.auto_add_options.limit`
- **Default**: 10 movies
- **Range**: 1–30
- **Purpose**: At most X movies are added per run, across all your regions, in chart order
- **Counts only films actually added** (since v2.2.0): films a filter or the ignore list skips, films already in Radarr and films Radarr rejects do not use a slot. With a limit of 1 and an ignored #1, the #2 film is added
- **Radarr outage**: A run stops adding after three films in a row that Radarr failed on (a timeout, a refused connection, a rejected API key or a server error)
- **Example**: Set to 5 to add at most 5 movies per run

### Enable Genre Filter
- **Field**: Checkbox ("Enable Genre Filter")
- **Default**: Disabled, Blacklist mode
- **Purpose**: Filter movies by genre
- **When Enabled**: Shows genre selection options
- **Options When Enabled**:
  - **Filter Mode**: Radio buttons, **Whitelist** or **Blacklist**
  - **Genres**: A checkbox for each of 19 genres

### Allowed / Excluded Genres
- **Whitelist** ("Allowed Genres"): Only add movies with at least one of the checked genres
- **Blacklist** ("Excluded Genres"): Don't add movies with any of the checked genres
- **Genres offered**: Action, Adventure, Animation, Comedy, Crime, Documentary, Drama, Family, Fantasy, History, Horror, Music, Mystery, Romance, Science Fiction, TV Movie, Thriller, War, Western
- **Matching**: Against the genre names Radarr's lookup reports for the movie, exactly as written
- **Nothing checked**: The filter lets every movie through
- **Settings**: `boxarr.features.auto_add_options.genre_filter_enabled` / `genre_filter_mode` / `genre_whitelist` / `genre_blacklist`. Whitelist and blacklist selections are stored separately

### Enable Age Rating Filter
- **Field**: Checkbox
- **Purpose**: Filter movies by age rating, the certification Radarr's lookup reports for the movie (such as `PG-13`)
- **When Enabled**: Shows rating checkboxes
- **Available Ratings**:
  - G - General Audiences
  - PG - Parental Guidance
  - PG-13 - Parents Strongly Cautioned
  - R - Restricted
  - NC-17 - Adults Only
  - NR - Not Rated

### Allowed Age Ratings
- **Type**: Multiple checkboxes
- **Default**: None checked
- **Purpose**: Only add movies with selected ratings
- **Note**: Multiple selections allowed. With none checked, every movie passes. A movie with no rating passes too

### Ignore Re-releases
- **Field**: Checkbox
- **Default**: Disabled
- **Purpose**: Skip older movies being re-released
- **Logic**: Skips movies released before the year before the fetched week's year
- **Example**: Fetching a 2024 week skips movies released before 2023, whether it runs in 2024 or later
- **Use Case**: Keep classics that return to cinemas from being added

### Radarr Exclusions
- **Field**: None on the setup page; settings file or environment only
- **Setting**: `boxarr.features.auto_add_skip_radarr_exclusions` (env `BOXARR_FEATURES_AUTO_ADD_SKIP_RADARR_EXCLUSIONS`)
- **Default**: Enabled (since v2.3.0)
- **Purpose**: Auto-add skips a film on Radarr's exclusion list, such as one you deleted in Radarr with **Add exclusion** ticked, as Radarr's own import lists do
- **Needs**: Radarr 5.9 or later, whose movie lookup reports the exclusion. With an older Radarr, auto-add works as before
- **Details**: A skipped film uses no auto-add slot and is logged as "on Radarr's exclusion list". It stays on the weekly page as **Not in Radarr**, and **Add to Radarr** still adds it if you press it. A save from the setup page keeps the value you set
- **Turn off**:
```yaml
boxarr:
  features:
    auto_add_skip_radarr_exclusions: false
```

### Language Filter
- **Field**: Checkbox to enable + mode selector + searchable language picker
- **Setting**: `boxarr.features.auto_add_options.language_filter_enabled` / `language_filter_mode` / `language_whitelist` / `language_blacklist`
- **Default**: Disabled (when enabled, defaults to whitelist mode with `English`)
- **Modes**:
  - **Whitelist**: Only add movies in the selected languages
  - **Blacklist**: Skip movies in the selected languages
- **Purpose**: Filter auto-added movies by original language
- **Options**: Radarr's own language vocabulary — around 57 names. Boxarr fetches it live from your instance (`GET /api/v3/language`); if Radarr is unreachable or not configured yet, a bundled snapshot of the same list is offered instead. Any language already in your config is always shown, even if your Radarr doesn't report it.
- **Picker**: Type in the search box to narrow the list, then tick the languages you want. Whitelist and blacklist selections are stored separately, so saving in one mode no longer clears the other mode's list (the same applies to the genre filter).
- **Suggestions**: Chips above the list suggest the languages a local production from the selected **Box Office Regions** is usually tagged with (for example Japanese for Japan), combined across all selected regions. They are suggestions only — nothing is selected on your behalf.
- **Matching**: Names are compared against Radarr's `originalLanguage.name` for the movie, taken from Radarr's own lookup — *not* TMDB ISO codes. A name Radarr never reports can never match.
- **Legacy values**: Alternate spellings in an existing config are mapped onto Radarr's names on load: `Mandarin` and `Cantonese` → `Chinese`, `Farsi` → `Persian`, `Filipino` → `Tagalog`, `Brazilian Portuguese` → `Portuguese (Brazil)`, `Latin American Spanish` → `Spanish (Latino)`, `Castilian` → `Spanish`.
- **Whitelist mode is fail-closed**: a movie is auto-added only if its language matches an entry (an empty whitelist lets every movie through). If *none* of the whitelisted names exist in your Radarr's vocabulary the filter blocks every auto-add — Boxarr logs a **WARNING** naming the unmatchable entries so the state is visible in `/config/logs/boxarr.log`.

### Minimum Weekend Gross
- **Field**: Checkbox ("Enable Minimum Gross Filter") + number input ("Minimum Weekend Gross (USD)")
- **Setting**: `boxarr.features.auto_add_options.min_gross_enabled` (env `BOXARR_FEATURES_AUTO_ADD_MIN_GROSS_ENABLED`) and `min_gross` (env `BOXARR_FEATURES_AUTO_ADD_MIN_GROSS`)
- **Default**: Disabled, threshold `0`
- **Range**: 0 – 1,000,000,000,000 whole US dollars
- **Purpose**: Only auto-add movies that took at least this much over the **weekend** — the figure the chart is ranked by, not the cumulative total gross
- **Several regions**: A movie is compared by its best weekend gross in any of your regions (since v2.2.0)
- **Currency**: US dollars for every region; Box Office Mojo reports all regional charts in USD, so no conversion is applied
- **Choosing a value**: Highly region-dependent. Small markets gross orders of magnitude less than the US & Canada chart — the top Indian release of a recent weekend took about $56,000, so a domestic-sized threshold would filter out an entire chart.
- **Unknown grosses pass**: when a gross could not be parsed at all, the movie is *not* filtered out (the filter fails open) and a line is logged
- **Runs early**: the check happens before the Radarr/TMDB lookup, so a movie below the threshold costs no Radarr request
- **Not a hard block**: movies below the threshold still appear on the weekly page and keep their manual **Add to Radarr** button
- **Note**: Regenerating an older week compares that week's historical grosses against today's threshold

In `/config/local.yaml`:

```yaml
boxarr:
  features:
    auto_add_options:
      min_gross_enabled: true
      min_gross: 1000000   # USD, whole dollars
```

### Auto-Tag
- **Field**: Checkbox ("Auto tag movies added to Radarr") + text input ("Tag Label"), just below **Auto-Add Missing Movies**
- **Default**: Enabled, label = `boxarr`
- **Purpose**: Automatically tag movies added by Boxarr in Radarr
- **Label rules**: Single word, no spaces, max 20 characters
- **Use Case**: Easily identify which movies were added by Boxarr in your Radarr library
- **Cleaning up**: Boxarr never deletes films. To remove what it added, filter your Radarr movies by the tag and delete the ones you no longer want. A film that was already in Radarr is never tagged, so your own films are not touched. Many charting films are still only in cinemas, so remove by how long ago they were added rather than by when they left the chart

## Quality Upgrade Buttons

A checkbox at the end of **Automation Settings** ("Quality Upgrade Buttons"), setting `boxarr.features.quality_upgrade`, checked by default.

### Purpose
- Shows an **Upgrade to Ultra-HD** button on weekly-page and Overview cards
- Only appears for movies already in Radarr, and not for those already on the Ultra-HD (upgrade) profile
- The button always reads "Upgrade to Ultra-HD", whatever your **Upgrade Quality Profile** is called

### How It Works
- Clicking the button asks for confirmation
- It changes the movie's quality profile in Radarr to the **Upgrade Quality Profile**
- Triggers a new search for the movie in Radarr

## Scheduler Debug

Monitor and control the update scheduler. The section is shown once Radarr is configured, and is collapsed until you click its heading. Its status is read when the page loads, when you open the section, after **Trigger Now** or **Reload**, and on **Refresh Status**.

### Service Status
- **Display**: "Running" when the weekly job is scheduled, "Running (No Jobs)" when automatic updates were turned off while Boxarr ran, "Not Running" when they were off at startup
- **Indicator**: A 🟢, 🟡 or 🔴 badge beside the **Scheduler Debug** heading, for the three states above
- **Purpose**: Verify scheduler is operational

### Next Run
- **Display**: Date and time of next scheduled update, in the scheduler timezone (since v2.2.0), with the time left
- **Format**: Follows the browser's locale and names the zone, e.g. `1/9/2025, 10:00:00 PM EST (in 2d 5h 30m)`
- **Shows**: "No scheduled runs" while automatic updates are off

### Last Run
- **Display**: Date and time of the latest scheduled run, **Trigger Now**, or **Update Last Week** on the Weeks page, with its result (**Update Week** and **Regenerate** are not recorded here):
  - "(7/10 matched)" for a complete run
  - "(7/10 matched, France failed)" when the week was written without a region that failed
  - "(no chart)" when Box Office Mojo had no chart in any of several regions; this is not a failure
  - "(failed)" otherwise, with the run's error on hover (failed runs are saved since v2.2.0)
- **Format**: Locale date and time, in the browser's timezone (Next Run is in the scheduler's)
- **Shows**: "No previous runs" if not yet run

### Active Jobs
- **Display**: Number of jobs the scheduler holds
- **Normal**: 1 while the weekly update is scheduled, 0 while automatic updates are off

### Timezone
- **Display**: The zone the job fires in: the [scheduler timezone](#scheduler-timezone), or the host's when that names no known zone
- **Example**: `America/New_York`
- **Important**: Update Day and Update Time are in this zone

### Manual Controls
- **Trigger Now**: Run an update now, after a confirmation, whether or not automatic updates are on
- **Reload**: Apply the current schedule to the scheduler, as a save does (since v2.2.0). With automatic updates on, it starts a scheduler that is not running, for example because updates were off when Boxarr started. With them off, it removes the scheduled job. It does not re-read `local.yaml`: restart Boxarr after editing the file
- **Refresh Status**: Read the scheduler status again

## UI Settings

Customize the interface appearance.

### Theme
- **Field**: Dropdown selector
- **Setting**: `boxarr.ui.theme`
- **Options**:
  - Light - Light background theme
  - Dark - Dark background theme
  - Follow System - Follow the system preference (saved as `auto`)
- **Default**: Light
- **Dropdown**: Shows the theme picked in this browser, or **Follow System** when none was picked here, whatever the saved setting is. A save stores what the dropdown shows, so a save from a browser that never picked a theme stores `auto`. Pick **Light** or **Dark** before saving to keep that as the default
- **Changes**: Apply immediately in this browser, which remembers the choice; **Save Configuration** also stores it as the default theme

> **Legacy migration:** If your config contained the old `purple` or `blue` theme values, they are automatically mapped to `light` on startup.

### Hide Ignored Movies
- **Field**: Checkbox ("Hide ignored movies")
- **Setting**: `boxarr.ui.hide_ignored` (env `BOXARR_UI_HIDE_IGNORED`)
- **Default**: Disabled
- **Purpose**: Remove ignored movies from the weekly pages and the Overview lists entirely, instead of just dimming them and showing an **Ignored** badge
- **Escape hatch**: The Overview page's **Ignored** tab always lists them, so a movie can always be un-ignored
- **Weekly pages**: Show a **👁️ Show N ignored** button to reveal the hidden cards for that week
- **Rank badges**: Ranks reflect the chart position, so the visible cards show a gap where a hidden movie was
- **Note**: This is display-only — ignoring a movie already excludes it from auto-add regardless of this setting

## Advanced Settings

A collapsible section just above the Save button, closed by default: click its heading (▸) to open it. It holds two things, described below: **Genre-Based Root Folders** and the read-only **URL Base (for Reverse Proxy)**.

## Genre-Based Root Folders (Optional)

Organize movies into different folders based on genre. This is inside **Advanced Settings**.

### Enable Genre-Based Organization
- **Field**: Checkbox
- **Purpose**: Automatically sort movies by genre
- **When Enabled**: Movies Boxarr adds, automatically or with **Add to Radarr**, go to the folder of the first rule that matches one of their genres. Movies already in Radarr are not moved

### Quick Overview
- **Genres**: Picked from a multi-select list of 19 genres (hold Ctrl or Cmd to pick several)
- **Target Folder**: Picked from a dropdown of Radarr's root folders; the ↻ button reloads the list
- **Priority**: The rule's position, 0 at the top; rules are checked from the top down
- **Example**: Horror, Thriller → `/movies/scary`

For detailed configuration instructions, examples, and best practices, see the **[Genre-Based Root Folders](Genre-Based-Root-Folders)** documentation page.

## Active Rules

Shows currently configured genre folder rules.

### Table Columns
- **Genres**: Genre names for the rule
- **Target Folder**: Destination path, with a ⚠ when Radarr does not list that folder
- **Priority**: The rule's position, from 0 at the top
- **Actions**: ↑ / ↓ (move the rule) and ✕ (remove it)

### Managing Rules
- **Add Rule**: Under **Add New Rule**, select genres and a target folder, then click **+ Add Rule**
- **Edit Rule**: There is no edit button: remove the rule and add it again
- **Delete Rule**: Click ✕
- **Reorder**: Click ↑ or ↓
- **Saving**: Rule changes are kept only when you click **Save Configuration**
- **Removing every rule**: A save with no rules keeps the stored ones, so they come back. To stop using genre folders, uncheck **Enable Genre-Based Organization** and save. The rules are kept but not used

## How it works

The **ℹ️ How it works** box under the rules explains how a folder is chosen.

### First Matching Rule
- Rules evaluated top to bottom
- First matching genre determines folder
- No match uses default root folder
- A matched folder that Radarr does not list also falls back to the default root folder

## Current URL Base

The **URL Base (for Reverse Proxy)** field, inside **Advanced Settings**, shows the URL base Boxarr runs under. It is read-only.

### Display
- The current base, `/` (root) or e.g. `/boxarr/`
- The address the app is reached at, e.g. `http://your-server/boxarr/`

### Setting It
- Set the `BOXARR_URL_BASE` environment variable (e.g. `BOXARR_URL_BASE=boxarr`), or `boxarr.url_base` in `local.yaml`, and restart Boxarr; the page cannot change it
- Leading and trailing slashes are removed
- See [Reverse Proxy Setup](Reverse-Proxy-Setup)

## How to Configure

Instructions for accessing configuration.

### Access Methods
1. **Initial Setup**: `/setup`; while no Radarr API key is configured, `/` redirects there
2. **Settings Page**: The **Settings** link in the navigation bar opens `/setup`; `/settings` redirects to it
3. **Direct Edit**: Modify config files (advanced)

### Settings Files
Boxarr reads **one** settings file, the first of these it finds. The first two are in its data directory (`/config` in Docker):

1. `local.yaml` if it exists — the file the setup page saves to;
2. otherwise `config.yaml`;
3. otherwise the bundled `config/default.yaml` (`/app/config/default.yaml` in the Docker image). Among its defaults, it turns **Auto-Add Missing Movies** on, which is off in Boxarr's built-in defaults. It is never written, and is no longer read once `local.yaml` exists.

- **First save**: When there is no `local.yaml` yet, the setup page's first save starts from `config.yaml`, so every setting written there is kept in the new `local.yaml`, and the values from the page are written over them (since v2.2.0; before, settings kept only in `config.yaml`, such as `url_base`, the scheduler timezone, `log_level`, `radarr.search_for_movie` and the genre root folders, went back to their defaults). `config.yaml` itself is never written or deleted.
- **After that**: `config.yaml` is no longer read. Boxarr logs a warning while both files exist ("/config/config.yaml is not read: /config/local.yaml, which the setup page saves to, takes its place. Make changes in /config/local.yaml."). Edit `local.yaml` from then on.
- **Existing installs**: An install that already had a `local.yaml` before v2.2.0 is not changed. Copy any setting still missing from `config.yaml` into `local.yaml`.
- **Environment variables** override both files.
- **Sign-in** (since v2.4.0) is never read from these files: it lives in `auth.json` and the `BOXARR_AUTH_*` variables (see [Security](#security)).

### Best Practices
1. Test connection before saving
2. Start with conservative settings
3. Monitor first automatic run
4. Adjust filters based on results
5. Check logs for any issues

## Save Configuration

### Save Configuration Button
- **Location**: Bottom of the page (bottom right, beside **← Back to Dashboard**, once Radarr is configured)
- **Color**: Purple/blue gradient
- **Enabled**: On a new setup, only after a successful **Test Connection**
- **Connection check**: Saving tests the Radarr connection first and saves nothing if it fails ("Cannot save: Radarr connection failed")
- **Action**: Saves the settings to `/config/local.yaml` and applies them without a restart (since v2.2.0). The next run, scheduled or Trigger Now, uses the saved Radarr URL, API key, root folder and quality profile; a run already under way finishes on the settings it started with. The schedule (on/off, day and time) is applied to the running scheduler at once.
- **Confirmation**: Shows "✓ Configuration saved successfully! Redirecting..." and then opens the Weeks page (`/dashboard`)
- **Warning**: If the running scheduler cannot take the new schedule, the settings are still saved and an alert says so. Restart Boxarr to apply them.
- **Note**: Settings the page does not show and that Boxarr reads at startup, such as the URL base, the port and the log level, still need a restart
- **Keeps other settings**: Saving merges into `/config/local.yaml` (since v2.1.2). Settings the page does not show, such as `radarr.search_for_movie`, `radarr.monitor_option`, `boxarr.url_base` or a top-level `log_level`, are kept; before, a save removed them. The first save starts from `config.yaml` when there is no `local.yaml` yet (see [Settings Files](#settings-files)).

## Navigation

### Back to Dashboard
- Shown once Radarr is configured, beside **Save Configuration**
- Opens `/`, which shows the Overview page
- Leaves without saving; there is no unsaved-changes warning

## Security

**New in v2.4.0.** The **Security** section, below the settings form, turns sign-in on or off. It has its own **Save security settings** button; **Save Configuration** does not save it. Sign-in is off after an upgrade until you turn it on. The full reference is [Authentication](Authentication).

- **Sign-in**: **On** (a username and password on Boxarr's login page), **External** (your reverse proxy signs people in; offered once sign-in is on) or **Off**
- **Chart widgets**: **Public** (the default) or **Token**
- **Reverse proxy, cookie and session length** (closed by default): **Trusted proxies**, **Secure cookie** (`auto`, `always`, `never`), **Sign-in lasts (hours)** (24 by default) and **Keep me signed in (days)** (90 by default)
- **Current password**: needed for every change while sign-in is on (under External, once a password is set)
- **API key**, **Widgets** and **Sessions**: shown while sign-in is on

Sign-in settings are saved to `auth.json` in the data directory (`/config/auth.json` in Docker), never to `local.yaml`. Environment variables override them, and a field that one sets is read-only (`🔒 Set by <variable>`):

| Variable | Setting |
|----------|---------|
| `BOXARR_AUTH_METHOD` | Sign-in: `forms`, `external` or `none` |
| `BOXARR_AUTH_USERNAME` | Username |
| `BOXARR_AUTH_PASSWORD_FILE`, `BOXARR_AUTH_PASSWORD`, `BOXARR_AUTH_PASSWORD_HASH` | Password (one of them) |
| `BOXARR_AUTH_API_KEY_FILE`, `BOXARR_AUTH_API_KEY` | API key (one of them) |
| `BOXARR_AUTH_WIDGETS`, `BOXARR_AUTH_WIDGET_TOKEN` | Chart widgets, and their token |
| `BOXARR_AUTH_TRUSTED_PROXIES` | Trusted proxies |
| `BOXARR_AUTH_COOKIE_SECURE` | Secure cookie |
| `BOXARR_AUTH_SESSION_HOURS`, `BOXARR_AUTH_REMEMBER_DAYS` | Sign-in lasts, Keep me signed in |

Defaults, limits and what an invalid value does: [Environment variables](Authentication#environment-variables).

## Tips for Configuration

### Initial Setup
1. Start with auto-add disabled (it is checked on a new install, so uncheck it)
2. Test with manual additions first
3. Configure filters before enabling automation
4. Set reasonable movie limits

### Performance
1. Lower movie limits reduce API calls
2. The minimum weekend gross filter skips a movie before any Radarr lookup; the genre, rating and language filters run after the lookup
3. Schedule during off-peak hours

### Maintenance
1. Review logs weekly
2. Adjust filters based on additions
3. Monitor disk space
4. Update quality profiles as needed

---

[← Initial Setup](Initial-Setup) | [Home](Home) | [Box Office Tracking →](Box-Office-Tracking)
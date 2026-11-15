# Configuration Guide

Complete reference for all Boxarr configuration options available through the web interface at `http://your-server:8888/setup` or `/settings`.

![Boxarr Settings Page](screenshots/setup.png)

## Radarr Connection

The first section establishes the connection to your Radarr instance.

### Radarr URL
- **Field**: Text input for your Radarr server address
- **Format**: `http://[host]:[port]` or `https://[host]:[port]`
- **Examples**: 
  - `http://192.168.1.100:7878`
  - `https://radarr.mydomain.com`
  - `http://radarr:7878` (Docker network)
- **Note**: Include the protocol (http/https) and port number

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
- **Purpose**: Verify Radarr connection before saving
- **Success**: Green checkmark appears
- **Failure**: Red error message with details
- **Always test** before saving configuration

## Quality Settings

Configure how movies are added to your library.

### Root Folder
- **Field**: Dropdown selector
- **Options**: Populated from Radarr's configured root folders
- **Purpose**: Default storage location for new movies
- **Example**: `/movies`, `/media/movies`, `/mnt/storage/movies`
- **Note**: Can be overridden by genre-based folders (see below)

### Default Quality Profile
- **Field**: Dropdown selector
- **Options**: Populated from Radarr's quality profiles
- **Purpose**: Quality profile used when automatically adding movies
- **Common Options**:
  - `HD-1080p` - Standard high definition
  - `HD-720p` - Lower quality, smaller files
  - `Ultra-HD` - 4K quality
  - `Remux` - Highest quality
- **Recommendation**: Choose based on storage capacity and bandwidth

### Upgrade Quality Profile (Optional)
- **Field**: Dropdown selector
- **Default**: Ultra-HD
- **Purpose**: Profile used when manually upgrading a movie's quality
- **Usage**: Applied when clicking "Upgrade" button on dashboard
- **Best Practice**: Set higher than default profile

### Minimum Availability (Optional)
- **Field**: Checkbox to enable + dropdown selector
- **Default**: Disabled
- **Options**: `announced`, `inCinemas`, `released`
- **Purpose**: Set the minimum availability status when adding movies to Radarr
- **When disabled**: Radarr's own default applies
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
- **Fields**: Two dropdowns. **Update Day** offers Monday to Sunday; **Update Time** offers 10:00 PM, 11:00 PM and 12:00 AM to 3:00 AM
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
- **Purpose**: Automatically add movies not in your library
- **Works with**: Enable Automatic Updates setting
- **Caution**: Can add many movies if not filtered

## Filter Settings

Control which movies are automatically added.

### Box Office Fetch Limit
- **Field**: Dropdown ("Box Office Fetch Limit (per region)")
- **Setting**: `boxarr.features.box_office_limit`
- **Default**: 10
- **Range**: 1–30
- **Purpose**: Number of movies to fetch from **each** region's Box Office Mojo chart every week (per region since v2.2.0): with 10 and 3 regions, up to 30 chart rows are read
- **Note**: This controls the total movies displayed, not just auto-added ones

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
- **Setting**: `boxoffice_timeout` (env `BOXOFFICE_TIMEOUT`)
- **Default**: 120 seconds
- **Range**: 5–600 seconds
- **Purpose**: HTTP timeout for requests to Box Office Mojo
- **Retries**: Each fetch is attempted up to 3 times, with a 2s then 4s backoff between attempts, before failing
- **When to increase**: Slow networks or when Box Office Mojo is responding slowly
- **Note**: Preserved across configuration saves (along with the Radarr timeout)

### Maximum Movies to Auto-Add
- **Field**: Dropdown
- **Default**: 10 movies
- **Range**: 1–30
- **Purpose**: At most X movies are added per run, across all your regions, in chart order
- **Counts only films actually added** (since v2.2.0): films a filter or the ignore list skips, films already in Radarr and films Radarr rejects do not use a slot. With a limit of 1 and an ignored #1, the #2 film is added
- **Radarr outage**: A run stops adding after three films in a row that Radarr failed on (a timeout, a refused connection, a rejected API key or a server error)
- **Example**: Set to 5 to add at most 5 movies per run

### Enable Genres Filter
- **Field**: Checkbox
- **Purpose**: Filter movies by genre
- **When Enabled**: Shows genre selection options
- **Options When Enabled**:
  - **Filter Inputs**: Text fields for genres
  - **Include/Exclude modes**: Choose whitelist or blacklist approach

### Filter Inputs (Genres)
- **Include**: Only add movies with these genres
- **Exclude**: Don't add movies with these genres
- **Format**: Comma-separated list
- **Examples**: `Action, Adventure, Sci-Fi`
- **Case**: Case-insensitive matching

### Enable Age Rating Filter
- **Field**: Checkbox
- **Purpose**: Filter movies by MPAA rating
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
- **Default**: PG-13, R checked
- **Purpose**: Only add movies with selected ratings
- **Note**: Multiple selections allowed

### Ignore Re-releases
- **Field**: Checkbox
- **Purpose**: Skip older movies being re-released
- **Logic**: Ignores movies released before (current year - 1)
- **Example**: In 2024, skips movies released before 2023
- **Use Case**: Avoid duplicate additions of classic re-releases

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
- **Whitelist mode is fail-closed**: a movie is auto-added only if its language matches an entry. If *none* of the whitelisted names exist in your Radarr's vocabulary the filter blocks every auto-add — Boxarr logs a **WARNING** naming the unmatchable entries so the state is visible in `/config/logs/boxarr.log`.

### Minimum Weekend Gross
- **Field**: Checkbox to enable + number input (USD)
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
- **Field**: Checkbox to enable + text input for tag label
- **Default**: Enabled, label = `boxarr`
- **Purpose**: Automatically tag movies added by Boxarr in Radarr
- **Label rules**: Single word, no spaces, max 20 characters
- **Use Case**: Easily identify which movies were added by Boxarr in your Radarr library

## Quality Upgrade Buttons

Quick upgrade options for existing movies.

### Purpose
- Shows buttons for upgrades to common quality profiles
- Only appears for movies already in library
- One-click quality profile changes

### How It Works
- When a movie exists at lower quality
- Clicking a profile button changes the movie's profile in Radarr
- Triggers new search for better quality

## Scheduler Debug

Monitor and control the update scheduler.

### Service Status
- **Display**: "Running" when the weekly job is scheduled, "Running (No Jobs)" when automatic updates were turned off while Boxarr ran, "Not Running" when they were off at startup
- **Green indicator**: Service is active
- **Purpose**: Verify scheduler is operational

### Next Run
- **Display**: Date and time of next scheduled update, in the scheduler timezone (since v2.2.0), with the time left
- **Format**: `01/09/2025, 22:00:00` (based on locale)
- **Updates**: After each run or configuration change
- **Shows**: "No scheduled runs" while automatic updates are off

### Last Run
- **Display**: Date and time of last update, with its result:
  - "(7/10 matched)" for a complete run
  - "(7/10 matched, France failed)" when the week was written without a region that failed
  - "(no chart)" when Box Office Mojo had no chart in any of several regions; this is not a failure
  - "(failed)" otherwise, with the run's error on hover (failed runs are saved since v2.2.0)
- **Format**: Locale date and time, in the browser's timezone (Next Run is in the scheduler's)
- **Shows**: "No previous runs" if not yet run

### Active Jobs
- **Display**: Number of currently running jobs
- **Normal**: Should be 0 or 1
- **Purpose**: Monitor for stuck jobs

### Timezone
- **Display**: The zone the job fires in: the [scheduler timezone](#scheduler-timezone), or the host's when that names no known zone
- **Example**: `America/New_York`
- **Important**: Update Day and Update Time are in this zone

### Manual Controls
- **Trigger Now**: Run an update now, whether or not automatic updates are on
- **Reload**: Apply the current schedule to the scheduler, as a save does (since v2.2.0). With automatic updates on, it starts a scheduler that is not running, for example because updates were off when Boxarr started. With them off, it removes the scheduled job. It does not re-read `local.yaml`: restart Boxarr after editing the file
- **Refresh Status**: Read the scheduler status again

## UI Settings

Customize the interface appearance.

### Theme
- **Field**: Dropdown selector
- **Options**:
  - Dark - Dark background theme
  - Light - Light background theme
  - Auto - Follow system preference
- **Default**: Light
- **Changes**: Apply immediately

> **Legacy migration:** If your config contained the old `purple` or `blue` theme values, they are automatically mapped to `light` on startup.

### Cards Per Row
- **Purpose**: Control the number of movie cards displayed per row at each screen size
- **Breakpoints**:

| Breakpoint | Default | Range |
|-----------|---------|-------|
| Mobile | 1 | 1–3 |
| Tablet | 3 | 2–4 |
| Desktop | 5 | 3–6 |
| 4K | 5 | 4–8 |

### Show Descriptions
- **Field**: Checkbox
- **Default**: Enabled
- **Purpose**: Toggle movie overview/description text on dashboard cards
- **When disabled**: Cards show only poster, title, and status — more compact layout

### Hide Ignored Movies
- **Field**: Checkbox ("Hide ignored movies")
- **Setting**: `boxarr.ui.hide_ignored` (env `BOXARR_UI_HIDE_IGNORED`)
- **Default**: Disabled
- **Purpose**: Remove ignored movies from the weekly pages and the Overview lists entirely, instead of just dimming them and showing an **IGNORED** badge
- **Escape hatch**: The Overview page's **Ignored** tab always lists them, so a movie can always be un-ignored
- **Weekly pages**: Show a **👁️ Show N ignored** button to reveal the hidden cards for that week
- **Rank badges**: Ranks reflect the chart position, so the visible cards show a gap where a hidden movie was
- **Note**: This is display-only — ignoring a movie already excludes it from auto-add regardless of this setting

## Advanced Settings

Additional configuration options.

### Purpose
- Access to less common settings
- Technical configuration options
- Debugging features

### When to Use
- Only modify if you understand the implications
- Most users won't need these settings
- Can affect system performance

## Genre-Based Root Folders (Optional)

Organize movies into different folders based on genre.

### Enable Genre-Based Organization
- **Field**: Checkbox
- **Purpose**: Automatically sort movies by genre
- **When Enabled**: Movies placed in genre-specific folders

### Quick Overview
- **Genres**: List of genres to match
- **Path**: Folder path for matched movies  
- **Priority**: Order of evaluation (0 = highest)
- **Example**: Horror, Thriller → `/movies/scary`

For detailed configuration instructions, examples, and best practices, see the **[Genre-Based Root Folders](Genre-Based-Root-Folders)** documentation page.

## Active Rules

Shows currently configured genre folder rules.

### Table Columns
- **Genres**: Genre names for the rule
- **Target Folder**: Destination path
- **Priority**: Execution order
- **Actions**: Edit/Delete buttons

### Managing Rules
- **Add Rule**: Click "+" button
- **Edit Rule**: Click pencil icon
- **Delete Rule**: Click trash icon
- **Reorder**: Drag to change priority

## How it works

Information section explaining Boxarr's operation.

### Process Overview
1. Boxarr fetches box office data from its data source
2. Compares with your Radarr library
3. Identifies missing movies
4. Applies configured filters
5. Adds filtered movies to Radarr

### First Matching Rule
- Rules evaluated top to bottom
- First matching genre determines folder
- No match uses default root folder

## Current URL Base

Shows current Boxarr URL configuration.

### Display
- Shows base URL for Boxarr instance
- Example: `http://192.168.1.100:8888`
- Used for API endpoints and webhooks

### When Accessible At
- Shows alternative access URLs
- Useful for reverse proxy setups
- Example: `https://boxarr.mydomain.com`

## How to Configure

Instructions for accessing configuration.

### Access Methods
1. **Initial Setup**: `/setup` on first run
2. **Settings Page**: `/settings` after setup
3. **Direct Edit**: Modify config files (advanced)

### Settings Files
Boxarr reads **one** settings file from its data directory (`/config` in Docker):

1. `local.yaml` if it exists — the file the setup page saves to;
2. otherwise `config.yaml`.

- **First save**: When there is no `local.yaml` yet, the setup page's first save starts from `config.yaml`, so every setting written there is kept in the new `local.yaml`, and the values from the page are written over them (since v2.2.0; before, settings kept only in `config.yaml`, such as `url_base`, the scheduler timezone, `log_level`, `radarr.search_for_movie` and the genre root folders, went back to their defaults). `config.yaml` itself is never written or deleted.
- **After that**: `config.yaml` is no longer read. Boxarr logs a warning while both files exist ("/config/config.yaml is not read: /config/local.yaml, which the setup page saves to, takes its place. Make changes in /config/local.yaml."). Edit `local.yaml` from then on.
- **Existing installs**: An install that already had a `local.yaml` before v2.2.0 is not changed. Copy any setting still missing from `config.yaml` into `local.yaml`.
- **Environment variables** override both files.

### Best Practices
1. Test connection before saving
2. Start with conservative settings
3. Monitor first automatic run
4. Adjust filters based on results
5. Check logs for any issues

## Save Configuration

### Save Configuration Button
- **Location**: Bottom right of page
- **Color**: Purple/blue gradient
- **Action**: Saves the settings to `/config/local.yaml` and applies them without a restart (since v2.2.0). The next run, scheduled or Trigger Now, uses the saved Radarr URL, API key, root folder and quality profile; a run already under way finishes on the settings it started with. The schedule (on/off, day and time) is applied to the running scheduler at once.
- **Confirmation**: Shows success message
- **Warning**: If the running scheduler cannot take the new schedule, the settings are still saved and an alert says so. Restart Boxarr to apply them.
- **Note**: Settings the page does not show and that Boxarr reads at startup, such as the URL base, the port and the log level, still need a restart
- **Keeps other settings**: Saving merges into `/config/local.yaml` (since v2.1.2). Settings the page does not show, such as `radarr.search_for_movie`, `radarr.monitor_option`, `boxarr.url_base` or a top-level `log_level`, are kept; before, a save removed them. The first save starts from `config.yaml` when there is no `local.yaml` yet (see [Settings Files](#settings-files)).

## Navigation

### Back to Dashboard
- Returns to main box office view
- Unsaved changes warning appears
- Quick way to cancel configuration

## Tips for Configuration

### Initial Setup
1. Start with auto-add disabled
2. Test with manual additions first
3. Configure filters before enabling automation
4. Set reasonable movie limits

### Performance
1. Lower movie limits reduce API calls
2. Genre filters reduce processing
3. Schedule during off-peak hours

### Maintenance
1. Review logs weekly
2. Adjust filters based on additions
3. Monitor disk space
4. Update quality profiles as needed

---

[← Initial Setup](Initial-Setup) | [Home](Home) | [Box Office Tracking →](Box-Office-Tracking)
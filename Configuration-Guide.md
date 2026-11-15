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
- **Field**: Checkbox
- **Default**: Unchecked
- **Purpose**: Automatically add missing box office movies to Radarr
- **Recommendation**: Enable after testing manual additions

### Update Day
- **Field**: Dropdown selector
- **Options**: Sunday through Saturday
- **Default**: Sunday
- **Purpose**: Day of week to check for new box office data
- **Note**: Box office data typically updates on Tuesdays

### Update Time
- **Field**: Time selector
- **Default**: 10:00 PM
- **Format**: 12-hour (AM/PM) or 24-hour based on locale
- **Purpose**: Time to run the automatic update
- **Timezone**: Uses system timezone

### Auto-Add Missing Movies
- **Field**: Checkbox
- **Purpose**: Automatically add movies not in your library
- **Works with**: Enable Automatic Updates setting
- **Caution**: Can add many movies if not filtered

## Filter Settings

Control which movies are automatically added.

### Box Office Fetch Limit
- **Field**: Number input
- **Default**: 10
- **Range**: 1–30
- **Purpose**: Number of movies to fetch from Box Office Mojo each week
- **Note**: This controls the total movies displayed, not just auto-added ones

### Box Office Region
- **Field**: Dropdown selector
- **Setting**: `boxarr_features_box_office_region` (env `BOXARR_FEATURES_BOX_OFFICE_REGION`)
- **Default**: Domestic (US & Canada)
- **Purpose**: Choose which Box Office Mojo weekend chart to fetch. The domestic (US & Canada) chart is used by default; selecting another country appends its `?area=` code to the Box Office Mojo weekend URL.
- **Currency**: Box Office Mojo reports **every** regional chart in **US dollars**, so grosses stay comparable across regions and Boxarr applies no conversion.
- **Note**: Changing the region affects future fetches. Weeks already fetched keep the data they were fetched with — use a week's **Regenerate** button to re-fetch it with the current region.

### Box Office Timeout
- **Setting**: `boxoffice_timeout` (env `BOXOFFICE_TIMEOUT`)
- **Default**: 120 seconds
- **Range**: 5–600 seconds
- **Purpose**: HTTP timeout for requests to Box Office Mojo
- **Retries**: Each fetch is attempted up to 3 times, with a 2s then 4s backoff between attempts, before failing
- **When to increase**: Slow networks or when Box Office Mojo is responding slowly
- **Note**: Preserved across configuration saves (along with the Radarr timeout)

### Maximum Movies to Auto-Add
- **Field**: Number input with increment/decrement buttons
- **Default**: 10 movies
- **Range**: 1–30
- **Purpose**: Limit number of movies auto-added per update
- **Usage**: Only top X movies by box office ranking
- **Example**: Set to 5 to only add top 5 performers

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
- **Suggestions**: Chips above the list suggest the languages a local production from the selected **Box Office Region** is usually tagged with (for example Japanese for Japan). They are suggestions only — nothing is selected on your behalf.
- **Matching**: Names are compared against Radarr's `originalLanguage.name` for the movie, taken from Radarr's own lookup — *not* TMDB ISO codes. A name Radarr never reports can never match.
- **Legacy values**: Alternate spellings in an existing config are mapped onto Radarr's names on load: `Mandarin` and `Cantonese` → `Chinese`, `Farsi` → `Persian`, `Filipino` → `Tagalog`, `Brazilian Portuguese` → `Portuguese (Brazil)`, `Latin American Spanish` → `Spanish (Latino)`, `Castilian` → `Spanish`.
- **Whitelist mode is fail-closed**: a movie is auto-added only if its language matches an entry. If *none* of the whitelisted names exist in your Radarr's vocabulary the filter blocks every auto-add — Boxarr logs a **WARNING** naming the unmatchable entries so the state is visible in `/config/logs/boxarr.log`.

### Minimum Weekend Gross
- **Field**: Checkbox to enable + number input (USD)
- **Setting**: `boxarr.features.auto_add_options.min_gross_enabled` (env `BOXARR_FEATURES_AUTO_ADD_MIN_GROSS_ENABLED`) and `min_gross` (env `BOXARR_FEATURES_AUTO_ADD_MIN_GROSS`)
- **Default**: Disabled, threshold `0`
- **Range**: 0 – 1,000,000,000,000 whole US dollars
- **Purpose**: Only auto-add movies that took at least this much over the **weekend** — the figure the chart is ranked by, not the cumulative total gross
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
- **Display**: Shows "Running" or "Stopped"
- **Green indicator**: Service is active
- **Purpose**: Verify scheduler is operational

### Next Run
- **Display**: Date and time of next scheduled update
- **Format**: `01/09/2025, 22:00:00` (based on locale)
- **Updates**: After each run or configuration change

### Last Run
- **Display**: Date and time of last update
- **Format**: Same as Next Run
- **Shows**: "Never" if not yet run

### Active Jobs
- **Display**: Number of currently running jobs
- **Normal**: Should be 0 or 1
- **Purpose**: Monitor for stuck jobs

### Timezone
- **Display**: System timezone
- **Example**: `America/New_York`
- **Important**: Affects schedule times

### Manual Controls
- **Update Now**: Trigger immediate update
- **Restart**: Restart scheduler service
- **Scheduler Logs**: View detailed logs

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
- **Action**: Saves all settings and restarts services
- **Confirmation**: Shows success message
- **Note**: Some changes require service restart
- **Keeps other settings**: Saving merges into `/config/local.yaml` (since v2.1.2). Settings the page does not show, such as `radarr.search_for_movie`, `radarr.monitor_option`, `boxarr.url_base` or a top-level `log_level`, are kept; before, a save removed them.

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
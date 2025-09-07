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
- **Field**: Text input for authentication token
- **Location in Radarr**: Settings → General → Security → API Key
- **Format**: 32-character alphanumeric string
- **Security**: Keep this key secret and secure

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

### Maximum Movies to Add
- **Field**: Number input with increment/decrement buttons
- **Default**: 10 movies
- **Range**: 1-50 (or as configured)
- **Purpose**: Limit number of movies added per update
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
- **Default**: Dark
- **Changes**: Apply immediately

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

### How to Configure
1. Enable the checkbox
2. Define rules for each genre
3. Set folder paths for each rule
4. Specify priority order

### Rule Structure
- **Genres**: List of genres to match
- **Path**: Folder path for matched movies
- **Priority**: Order of evaluation (0 = highest)

### Example Configuration
- Horror, Thriller → `/movies/scary`
- Animation, Family → `/movies/family`
- Action, Adventure → `/movies/action`
- Default → `/movies/general`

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

[← Initial Setup](Initial-Setup) | [Home](Home) | [Auto-Add Movies →](Auto-Add-Movies)
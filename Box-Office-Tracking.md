# Box Office Tracking

Learn how Boxarr tracks weekly box office data and presents it in an intuitive interface.

## 📊 How Box Office Tracking Works

Boxarr automatically fetches the top movies from Box Office Mojo every week (configurable from 1 to 30 movies per region, default 10, for up to 5 regions), providing you with current trending movies to add to your collection.

![Box Office Flow Diagram](screenshots/box-office-flow.png)

### Data Source

**Box Office Mojo** provides:
- Weekly rankings (configurable fetch limit, 1–30 per region)
- Box office revenue (US & Canada by default, or up to 5 selectable regions)
- Theater count
- Week-over-week changes
- Movie titles and basic info
- **IMDb IDs** (extracted from release pages for high-confidence matching)

### Box Office Regions

By default Boxarr fetches the **US & Canada** (domestic) weekend chart. In **Setup/Settings → Box Office Regions** you can tick up to **5** Box Office Mojo regions instead, for example United Kingdom, Germany and Netherlands, with or without US & Canada (several regions since v2.2.0; see [Configuration Guide](Configuration-Guide#box-office-regions) for the setting's forms). For each region:

- Boxarr appends the region's `?area=` code to the Box Office Mojo weekend URL. US & Canada has no code.
- Grosses are reported in **US dollars** — Box Office Mojo publishes every regional chart in USD, so figures stay comparable across regions and Boxarr applies no conversion.
- The choice applies to **future** fetches. Weeks already fetched keep the regions they were fetched with — use a week's **Regenerate** button to re-fetch it for the regions configured now.
- Each market numbers its weekends by the day its weekend starts. For example, France starts on Wednesday, Germany on Thursday, and the UK and domestic on Friday. Boxarr maps every ISO week to that market's own weekend number. It also checks the weekend dates printed on the fetched page, so a market whose start day it does not know yet corrects itself after one extra request (since v2.1.1).
- An area code Box Office Mojo has no market for, such as `UK` (Box Office Mojo files the United Kingdom under `GB`), is an error for that region: "Box Office Mojo has no market 'UK' (did you mean GB?)". When no other region comes through, the run fails. Before v2.2.0, such a code stored the US & Canada chart as that region's week.

#### Several Regions

Each run fetches every configured region, one after another with a one-second pause between them, and stores the week as **one combined list**:

- A film that charts in several regions appears once. Rows are the same film when Box Office Mojo gives them the same IMDb ID, or, failing that, the same title. Two different IMDb IDs are never merged.
- A film's rank and grosses in the combined list come from its best rank in any region (a tie goes to the region listed first). The list is ordered by that rank, then by region order: #1 US & Canada, #1 Germany, #2 US & Canada, and so on.
- **Box Office Fetch Limit** (`box_office_limit`) applies to each region: with a limit of 10 and 3 regions, up to 30 chart rows are read each week.
- **Maximum Movies to Add** (`auto_add_limit`) is one cap per run across all regions, in combined chart order, and counts only the films actually added.
- **Minimum Weekend Gross** compares a film's best weekend gross in any region.

With one region, the weekly and Overview pages look as they did before v2.2.0.

#### When a Region Fails

If a region cannot be fetched, the others are still saved, and the run is reported as partial: Trigger Now and Regenerate say, for example, "Updated 2 of 3 regions (France failed)", and **Setup → Scheduler Debug → Last Run** shows "(7/10 matched, France failed)". The weekly page shows a banner for each region that did not come through:

| Status | Banner | Meaning |
|--------|--------|---------|
| `error` | "the chart could not be fetched; its movies are missing from this week" | The week was written without this region's films |
| `stale` | "the last update could not fetch this chart, so the chart fetched on ... is shown" | The region's rows from the week stored before were kept |
| `no_data` | "Box Office Mojo has no chart for this weekend" | Not a failure: Box Office Mojo published no chart for that region |

- If no region can be fetched, nothing is written and the run fails. A scheduled run or Trigger Now that fails is saved to the run history, and Last Run shows "(failed)".
- If none of several regions has a chart that weekend, the week is not updated, and Last Run shows "(no chart)".
- **Weeks stored before v2.2.0** are the exception: if any region fails while such a week is updated, the stored week is kept as it was and the run is reported as failed ("France failed, so the stored week was kept as it was"). It is replaced once every region answers.

### Update Cycle

1. **Wednesday 23:00** (default schedule `0 23 * * 2`, in the scheduler's timezone): the scheduler starts the update for the most recent complete weekend
2. **Fetch**: every configured region's chart is fetched and merged
3. **Data Processing**: Movies are matched with Radarr
4. **Storage**: Results saved to JSON files
5. **Display**: Dashboard updates with new week

See [Configuration Guide](Configuration-Guide#update-day-and-update-time) for the schedule and its timezone.

## 🎬 Weekly View Interface

### Main Dashboard

The dashboard displays all tracked weeks:

![Dashboard Overview](screenshots/dashboard-main.png)

**Features:**
- **Week navigation** dropdown for quick access
- **Current week** prominently displayed
- **Historical weeks** in chronological order
- **Week management** options (delete old weeks)

### Week Details Page

Each week shows detailed box office information:

![Weekly View](screenshots/weekly-view-detailed.png)

#### Movie Cards Display

Each movie card shows:

| Element | Description |
|---------|-------------|
| **Rank Badge** | Position in box office (#1-10) |
| **Movie Poster** | TMDB artwork or placeholder |
| **Title** | Movie name with year |
| **Revenue** | Box office earnings |
| **Theaters** | Number of screens |
| **Status Badge** | Radarr status indicator |
| **Action Buttons** | Add/Upgrade options |

### Status Indicators

Movies display different statuses based on Radarr:

![Status Indicators](screenshots/status-indicators.png)

| Status | Color | Description | Actions Available |
|--------|-------|-------------|-------------------|
| **Downloaded** | Green | In your library | Upgrade Quality |
| **Downloading** | Blue | Currently downloading | View Progress |
| **Missing** | Orange | In Radarr, not downloaded | Search/Manual |
| **Not in Radarr** | Red | Not added to Radarr | Add to Radarr |
| **In Cinemas** | Purple | Theatrical release only | Wait/Pre-order |

### Several Regions on the Weekly Page

A week fetched with several regions (or one where a region did not come through) gets these extra elements (since v2.2.0). A week of one region looks as before.

- **Regions line**: names each region of the week. Hover a name to see the Box Office Mojo weekend it covers; ⚠️ marks a region that did not come through, and a banner below explains it (see [When a Region Fails](#when-a-region-fails)).
- **Tabs** `All | US & Canada | France | ...`: **All** shows the combined list. A region tab (`?region=FR`, or `?region=domestic` for US & Canada) shows only the films that charted in that region, with that region's ranks and weekend grosses, in that region's order. Previous/Next keep the selected tab.
- **Region tag** on each rank badge, such as `#1 DOM` or `#3 FR`: the region the rank is from. `DOM` is US & Canada.
- **"Also:" line**: the film's other appearances, such as `Also: #3 RO · #2 GB`.
- In the **All** view, the weekend gross names its region: `Weekend (RO): $200,000`.

Elsewhere, in weeks with several regions:

- The Overview page's best-rank badge names the region of that rank, such as `#2 FR`.
- The widget prints the region tag after each title, and the widget JSON carries `region_tag` (see [API Reference](API-Reference#widget-embeddable)).

## 🔄 Movie Matching System

### How Matching Works

Boxarr uses intelligent matching to link box office titles with Radarr:

```python
# Matching priority:
1. IMDb ID match (highest confidence — extracted from Box Office Mojo release pages)
2. Exact title + year match
3. Normalized title match
4. Fuzzy matching (>85% similarity)
5. Manual TMDB search
```

### IMDb ID Extraction

Boxarr follows each movie's link on Box Office Mojo to its release page and extracts the IMDb ID (e.g., `tt27047903`). This ID is then used to match directly against your Radarr library, providing the most reliable match possible before falling back to title-based strategies.

When the chart film and a library film both have an IMDb ID and the IDs differ, Boxarr does not match them by title either (since v2.1.2). A new sequel, spin-off or remake, such as "Wicked: For Good" or "Superman" (2025), is no longer shown as the older film you already have, and with auto-add on it can now be added. Weeks stored before the upgrade keep their old links until you **Regenerate** them.

Since v2.2.0, the matcher skips only that conflicting library film and then tries a library film with the same whole title (exact, normalized, or without its leading article) whose IMDb ID does not differ. For example, the 2025 "Superman" that Radarr lists without an IMDb ID is matched even when the 1978 film is in your library too. Base titles, subtitles and fuzzy matching are not tried again, so "Avatar: Fire and Ash" is never matched to "Avatar: The Way of Water".

### Picking the Exact Film

A title search can return several films with the same title, such as "Superman" (1978 and 2025). For a film that is not matched to your library, the weekly card (poster, year, TMDB ID), **Add to Radarr**, **Ignore**, auto-add and the metadata repair all pick the film by Box Office Mojo's IMDb ID (since v2.2.0):

1. the title search result with that IMDb ID;
2. if there is none, Radarr's lookup of that IMDb ID;
3. otherwise the first result, preferring the card's year.

When the film found this way has a **different IMDb ID** than Box Office Mojo's, for example a new film TMDB does not list yet, Boxarr treats it as another film:

- The card shows no poster, year or TMDB ID, and has no Ignore button.
- Auto-add skips the film without using a slot, and tries again on the next run.
- **Add to Radarr** refuses with a message naming both IMDb IDs, and adds nothing. Add such a film in Radarr directly.

The status refresh after every scheduled update, and **Refresh Radarr Status** on the Overview page, also unlink stored cards that point at a film with another IMDb ID. Weeks stored before v2.2.0 do not have Box Office Mojo's IMDb ID: press **Regenerate** on such a week (or **Update Week** on the dashboard) to get exact-film picks for it. A film you ignored from a wrong card in an earlier version may have stored another film's TMDB ID; ignore it again from the corrected card.

### Title Normalization

The matcher handles common variations:

| Box Office Title | Normalized | Radarr Match |
|-----------------|------------|--------------|
| "Spider-Man: No Way Home" | "spiderman no way home" | ✅ Found |
| "F9: The Fast Saga" | "f9 fast saga" | ✅ Found |
| "The Batman (2022)" | "batman 2022" | ✅ Found |
| "Frozen II" | "frozen 2" | ✅ Found |

### Handling Mismatches

When automatic matching fails:

![Mismatch Handling](screenshots/mismatch-handling.png)

1. **TMDB Search**: Automatically searches for movie
2. **Manual Add**: Click "Add to Radarr" button
3. **Search Options**: Multiple TMDB results shown
4. **Select Correct**: Choose the right movie

## 🚫 Ignore List

You can ignore individual movies to prevent them from being auto-added to Radarr.

### How It Works

1. Click the **Ignore** button on any movie card
2. The movie receives an **IGNORED** badge on the dashboard
3. Auto-add will **skip** ignored movies during scheduled and manual updates
4. Ignored movies are stored locally by TMDB ID

### Hiding Ignored Movies

Enable **Hide ignored movies** (Setup/Settings → UI Settings, `boxarr.ui.hide_ignored`) to drop ignored movies from the weekly pages and the Overview lists entirely instead of dimming them:

- Each weekly page shows a **👁️ Show N ignored** button that reveals the hidden cards for that week.
- The Overview page's **Ignored** tab always lists them, so you can always un-ignore a movie.
- Rank badges keep the chart position, so the visible cards show a gap where a hidden movie was.

### Managing the Ignore List

- **View all ignored**: `GET /api/movies/ignore`
- **Add to ignore list**: Click "Ignore" on a movie card, or `POST /api/movies/ignore`
- **Un-ignore**: `DELETE /api/movies/ignore/{tmdb_id}`

See the [API Reference](API-Reference#ignore-list) for full endpoint details.

## 🔄 Regenerate Button

Each historical week has a **Regenerate** button that re-fetches box office data and re-matches movies for that specific week.

### When to Use

- To re-fetch a week stored before v2.1.1 for a market whose weekend numbering was fixed. For example, French weeks of 2026 hold the following weekend's chart.
- To get exact-film picks for a week stored before v2.2.0 (see [Picking the Exact Film](#picking-the-exact-film))
- After changing the box office regions: Regenerate fetches the regions configured now
- After changing matching or filter settings
- If a week's data appears incomplete or stale

### How It Works

1. Click **Regenerate** on a week's header
2. Boxarr re-fetches data from Box Office Mojo for that week, for every configured region
3. Movies are re-matched against your current Radarr library
4. The JSON data file is updated with fresh results

This calls `POST /api/scheduler/update-week` with the year and week number. The **Update Week** button in the dashboard's historical update dialog calls the same endpoint for the week or range you pick.

## 📅 Historical Data

### Viewing Past Weeks

Access historical data through:

1. **Dropdown Navigation**: Quick jump to any week
2. **Browse All**: Scroll through all weeks
3. **Search**: Find specific time periods

![Historical Navigation](screenshots/historical-nav.png)

### Data Retention

- **Default**: Keep 52 weeks (1 year)
- **Configurable**: Adjust in settings
- **Manual Cleanup**: Delete specific weeks
- **Auto-Cleanup**: Optional scheduled removal

### Week Information Display

Each week shows:

```
Week 45 - 2024
November 4-10, 2024
Total Revenue: $125.3M
Last Updated: 2 hours ago
```

## 🎯 Quick Actions

### Adding Movies

For movies not in Radarr:

![Add Movie Dialog](screenshots/add-movie-dialog.png)

1. Click **"Add to Radarr"**
2. Confirm movie details
3. Select quality profile (or use default)
4. Choose root folder (or auto-select by genre)
5. Click **"Add Movie"**

After the add, Boxarr links the movie in every stored week that lists it, so you don't need to regenerate. The week's chart is not fetched again: its movies, order and region stay as they were stored.

### Upgrading Quality

For movies already in library:

![Upgrade Dialog](screenshots/upgrade-dialog.png)

1. Click **"Upgrade Quality"**
2. Confirm upgrade profile
3. Movie re-searched with new profile
4. Download begins automatically

### Manual Search

Trigger manual search for missing movies:

1. Click **"Search"** button
2. Radarr searches indexers
3. Status updates in real-time
4. Download begins if found

## 📊 Revenue Analytics

### Box Office Metrics

View detailed financial data:

![Revenue Analytics](screenshots/revenue-analytics.png)

| Metric | Description |
|--------|-------------|
| **Weekend Gross** | 3-day weekend total |
| **Total Gross** | Cumulative earnings |
| **Theaters** | Theater count for that weekend |
| **Week Change** | Percentage change |

> All figures are in **US dollars**, including every non-domestic box office region — Box Office Mojo reports all of its regional charts in USD.
>
> Boxarr resolves these columns by their header name on the Box Office Mojo chart, so a column added or removed upstream cannot silently shift the values. If the header cannot be read at all, **Total Gross** and **Theaters** are left empty rather than guessed.

### Trending Indicators

Visual cues for performance:
- 📈 **Up Arrow**: Increasing revenue
- 📉 **Down Arrow**: Decreasing revenue
- 🆕 **New**: First week in theaters
- 🔥 **Hot**: Exceeding expectations

## 🔍 Filtering and Sorting

### Filter Options

Control what's displayed:

![Filter Options](screenshots/filter-options.png)

- **Hide Downloaded**: Show only missing
- **Show Only Available**: Hide pre-releases
- **Genre Filter**: Show specific genres
- **Rating Filter**: Filter by MPAA rating

### Sort Options

Organize movie display:
- **Box Office Rank** (default)
- **Revenue** (highest first)
- **Alphabetical**
- **Release Date**
- **Radarr Status**

## 🔄 Real-Time Updates

### Status Polling

The interface updates automatically:

```javascript
// Weekly pages: on load, every 5 seconds for the first minute, then every 30 seconds
- Check Radarr status (Downloaded, Missing, In Cinemas)
- Refresh quality info
// Overview page: once after load
// Connection indicator (/api/health): every 30 seconds
```

### Progress Indicators

For downloading movies:

![Download Progress](screenshots/download-progress.png)

- **Progress Bar**: Visual download status
- **Percentage**: Exact completion
- **ETA**: Estimated time remaining
- **Speed**: Current download rate

## 📱 Mobile Interface

### Responsive Design

Optimized for all devices:

![Mobile View](screenshots/mobile-view.png)

**Mobile Features:**
- **Swipe Navigation**: Between weeks
- **Touch Optimized**: Large tap targets
- **Compact Cards**: Space-efficient display
- **Quick Actions**: Accessible buttons

## 🎨 Customization Options

### Display Preferences

Configure in Settings → UI:

- **Cards per row**: Configurable per breakpoint (mobile 1, tablet 3, desktop 5, 4K 5)
- **Show descriptions**: Toggle movie overview text on cards
- **Theme**: Dark, Light, or Auto (follows system preference)

### Theme Options

- **Dark Mode**: Easy on the eyes
- **Light Mode**: Clean and bright
- **Auto**: Follows system preference

## 📈 Statistics Dashboard

### Weekly Statistics

View aggregate data:

![Weekly Stats](screenshots/weekly-stats.png)

- **Total Movies Tracked**: All-time count
- **Movies in Library**: Downloaded count
- **Success Rate**: Match percentage
- **Storage Used**: Library size
- **Average Quality**: Most common profile

## 🔧 Advanced Features

### Bulk Operations

Perform actions on multiple movies:

1. **Select Movies**: Check multiple items
2. **Choose Action**: Add all, search all
3. **Confirm**: Review before executing
4. **Process**: Watch real-time progress

### Export Options

Export box office data:

- **CSV Export**: Spreadsheet format
- **JSON Export**: Raw data
- **Report Generation**: PDF summary

## ✅ Best Practices

### Optimal Usage

1. **Review Weekly**: Check new additions each week
2. **Selective Adding**: Don't auto-add everything
3. **Quality Strategy**: Use different profiles strategically
4. **Storage Management**: Monitor disk usage
5. **Genre Organization**: Use folders effectively

### Maintenance Tips

1. **Clean Old Weeks**: Remove after 3-6 months
2. **Update Posters**: Refresh TMDB data periodically
3. **Check Matches**: Verify automatic matching
4. **Monitor Logs**: Watch for fetch errors

## 🆘 Troubleshooting

### Common Issues

| Issue | Solution |
|-------|----------|
| **No data for current week** | Wait for the scheduled update (default Wednesday 23:00) or trigger manually |
| **Movies not matching** | Check title variations, add manually |
| **Posters not loading** | Verify TMDB API access |
| **Status not updating** | Check Radarr connection |

### Getting Help

- Review [FAQ](FAQ)
- Check [Troubleshooting Guide](Troubleshooting)
- Search [GitHub Issues](https://github.com/iongpt/boxarr/issues)

---

[← Configuration Guide](Configuration-Guide) | [Home](Home) | [FAQ →](FAQ)
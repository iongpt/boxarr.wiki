# Box Office Tracking

Learn how Boxarr tracks weekly box office data and presents it in an intuitive interface.

## 📊 How Box Office Tracking Works

Boxarr automatically fetches the top movies from Box Office Mojo every week (configurable from 1 to 30 movies per region, default 10, for up to 5 regions), providing you with current trending movies to add to your collection.

### Data Source

From each **Box Office Mojo** weekend chart, Boxarr reads:
- Weekly rankings (configurable fetch limit, 1–30 per region)
- Weekend gross (US & Canada by default, or up to 5 selectable regions)
- Total gross, theater count and weeks in release
- Movie titles and the link to each release page
- **IMDb IDs** (extracted from release pages for high-confidence matching)

### Box Office Regions

By default Boxarr fetches the **US & Canada** (domestic) weekend chart. In **Setup/Settings → Box Office Regions** you can tick up to **5** Box Office Mojo regions instead, for example United Kingdom, Germany and Netherlands, with or without US & Canada (several regions since v2.2.0; see [Configuration Guide](Configuration-Guide#box-office-regions) for the setting's forms). For each region:

- Boxarr appends the region's `?area=` code to the Box Office Mojo weekend URL. US & Canada has no code.
- Grosses are reported in **US dollars** — Box Office Mojo publishes every regional chart in USD, so figures stay comparable across regions and Boxarr applies no conversion.
- The choice applies to **future** fetches. Weeks already fetched keep the regions they were fetched with — use a week's **Regenerate** button to re-fetch it for the regions configured now.
- Each market numbers its weekends by the day its weekend starts. For example, France starts on Wednesday, Germany on Thursday, and the UK and domestic on Friday. Boxarr maps every ISO week to that market's own weekend number. It also checks the weekend dates printed on the fetched page, so a market whose start day it does not know yet corrects itself after one extra request (since v2.1.1).
- An area code Box Office Mojo has no market for, such as `UK` (Box Office Mojo files the United Kingdom under `GB`), is an error for that region: "Box Office Mojo has no market 'UK' (did you mean GB?): it returned the domestic chart instead". When no other region comes through, the run fails. Before v2.2.0, such a code stored the US & Canada chart as that region's week.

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
3. **Data Processing**: Movies are matched with Radarr; with auto-add on, missing movies that pass the auto-add filters are added
4. **Storage**: Results saved to JSON files
5. **Display**: The new week appears on the Weeks page

See [Configuration Guide](Configuration-Guide#update-day-and-update-time) for the schedule and its timezone.

## 🎬 Weekly View Interface

### Main Dashboard

The **Weeks** page (`/weeks`, also served at `/dashboard`) lists every stored week. The **Movies** page (`/overview`) is the landing page.

![Weeks Page](screenshots/dashboard.png)

**Features:**
- **Status bar**: Radarr configuration, scheduler, auto-add, next update and the number of weekly pages
- **Update Last Week** fetches the most recent weekend now, like **Trigger Now**; **Update Historical Week** opens a dialog for one week or a range of weeks
- **View Last Week** opens the newest week on the page
- **Week cards**, newest first, each with its movie and matched counts, filtered by year and shown 10, 20, 50 or 100 per page
- **Week management**: a **Delete** button on each week card
- **Fix Missing Data** appears when stored movies that are not in Radarr lack a poster or TMDB ID

### Week Details Page

Each week shows detailed box office information.

#### Movie Cards Display

Each movie card shows:

| Element | Description |
|---------|-------------|
| **Rank Badge** | Chart position (#1 up to the fetch limit); with several regions, also the region tag |
| **Movie Poster** | TMDB artwork or placeholder |
| **Title** | Movie name, with the year and up to two genres below it |
| **Weekend Gross** | The weekend's gross, e.g. `Weekend: $10,471,712` |
| **Status Badge** | Radarr status indicator |
| **Quality** | The movie's Radarr quality profile, for movies in Radarr |
| **Action Buttons** | Add to Radarr or Upgrade to Ultra-HD, Ignore/Unignore, IMDb and Wikipedia links |

### Status Indicators

Movies display different statuses based on Radarr:

| Status | Color | Description | Actions Available |
|--------|-------|-------------|-------------------|
| **Downloaded** | Green | In Radarr, with a file | Upgrade to Ultra-HD¹ |
| **Missing** | Red | In Radarr, no file yet | Upgrade to Ultra-HD¹ |
| **In Cinemas** | Orange | In Radarr, no file, Radarr status "In Cinemas" | Upgrade to Ultra-HD¹ |
| **Not in Radarr** | Grey | Not in your Radarr library | Add to Radarr |

¹ Shown when **Quality Upgrade Buttons** is on, the **Upgrade Quality Profile** exists in Radarr, and the movie has another quality profile. A week just built by **Regenerate**, **Update Week** or **Update Range** can differ (see [Upgrading Quality](#upgrading-quality)). Every card with a TMDB ID also has **Ignore** (or **Unignore**).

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
2. Exact title match (each library title as written, normalized, without its leading article, and without its subtitle or trailing sequel number)
3. Special cases: colon removed, a year in the title such as "(2022)", Roman numeral sequels
4. Normalized title match (punctuation, leading article, subtitle, numbers vs. words)
5. Fuzzy matching (≥95% similarity)
```

### IMDb ID Extraction

Boxarr follows each movie's link on Box Office Mojo to its release page and extracts the IMDb ID (e.g., `tt27047903`). This ID is then used to match directly against your Radarr library, providing the most reliable match possible before falling back to title-based strategies.

When the chart film and a library film both have an IMDb ID and the IDs differ, Boxarr does not match them by title either (since v2.1.2). A new sequel, spin-off or remake, such as "Wicked: For Good" or "Superman" (2025), is no longer shown as the older film you already have, and with auto-add on it can now be added. Weeks stored before the upgrade keep their old links until you **Regenerate** them.

Since v2.2.0, the matcher skips only that conflicting library film and then tries a library film with the same whole title (exact, normalized, or without its leading article) whose IMDb ID does not differ. For example, the 2025 "Superman" that Radarr lists without an IMDb ID is matched even when the 1978 film is in your library too. Base titles, subtitles and fuzzy matching are not tried again, so "Avatar: Fire and Ash" is never matched to "Avatar: The Way of Water".

Since v2.2.1, a chart film with an IMDb ID is matched only by that ID or by its whole title. A library film without an IMDb ID is matched only when it has the same words in the same order, ignoring a leading article, case, punctuation, accents, "&" against "and", and a hyphen against a space. So "Avatar: Fire and Ash" is not matched to an "Avatar" or "Avatar 4" that Radarr lists without an IMDb ID. The same film listed without an IMDb ID under other words, such as "F1" for "F1: The Movie", shows "Not in Radarr" until the status refresh links it by its TMDB ID: the refresh runs after every scheduled update and from **Refresh Radarr Status** on the Overview page. Chart films without an IMDb ID, such as weeks stored before v2.2.0, still use every title strategy.

A subtitle starts at a colon, at a hyphen with spaces on both sides ("Spider-Man - No Way Home") or at two hyphens. A hyphen inside a word is part of the title (since v2.2.1): "Spider-Man" is no longer matched as "Spider", nor "X-Men" as "X". En and em dashes do not start a subtitle.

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

| Box Office Title | Radarr Title | Matched By |
|-----------------|--------------|------------|
| "Spider-Man No Way Home" | "Spider-Man: No Way Home" | ✅ Punctuation removed ("spiderman no way home") |
| "F9: The Fast Saga" | "F9" | ✅ Title without its subtitle ("F9") |
| "The Batman (2022)" | "The Batman" (2022) | ✅ Year in the title matches the film's year |
| "Frozen II" | "Frozen 2" | ✅ Roman numeral read as a number |

### Handling Mismatches

When a film is not matched to your library, its card shows **Not in Radarr**, with the poster, year and TMDB ID of the film Boxarr picked from Radarr's TMDB lookup (see [Picking the Exact Film](#picking-the-exact-film)). Boxarr shows no list of search results to choose from. Instead:

- **Add to Radarr** asks for confirmation and adds that film. If the film is already in your library, it is not added again: the stored weeks that list it are linked to it.
- **Refresh Radarr Status** on the Movies page, and the status refresh after every scheduled update, link stored cards whose Box Office Mojo IMDb ID or TMDB ID is in your library.
- **Regenerate** re-matches a week against your current library.

## 🚫 Ignore List

You can ignore individual movies to prevent them from being auto-added to Radarr.

### How It Works

1. Click the **Ignore** button on any movie card that has a TMDB ID
2. The card is dimmed and gets an **Ignored** badge on the weekly pages and the Movies page, and its Add to Radarr or upgrade button is hidden
3. Auto-add will **skip** ignored movies during scheduled and manual updates
4. Ignored movies are stored locally by TMDB ID, in `ignored_movies.json` in the data directory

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

Each weekly page has a **Regenerate** button that re-fetches box office data and re-matches movies for that specific week.

### When to Use

- To re-fetch a week stored before v2.1.1 for a market whose weekend numbering was fixed. For example, French weeks of 2026 hold the following weekend's chart.
- To get exact-film picks for a week stored before v2.2.0 (see [Picking the Exact Film](#picking-the-exact-film))
- After changing the box office regions: Regenerate fetches the regions configured now
- After changing the auto-add filters, with auto-add on: Regenerate adds the week's missing movies that now pass them
- If a week's data appears incomplete or stale

### How It Works

1. Click **Regenerate** in the week's header and confirm
2. Boxarr re-fetches data from Box Office Mojo for that week, for every configured region
3. Movies are re-matched against your current Radarr library
4. With auto-add on, missing movies that pass the auto-add filters are added to Radarr
5. The JSON data file is updated with fresh results

This calls `POST /api/scheduler/update-week` with the year and week number. The **Update Week** button (**Update Range** in range mode) in the Weeks page's **Update Historical Week** dialog calls the same endpoint for the week or each week of the range you pick.

## 📅 Historical Data

### Viewing Past Weeks

Access historical data through:

1. **Weeks page**: every stored week, newest first, with year filter buttons and pages
2. **← Previous / Next →** on a weekly page, shown when the neighbouring week is stored
3. **Movies page**: **Recent Weeks** links to the five newest weeks, and each card's 📅 **N weeks** badge links to the weeks the movie charted in

### Data Retention

- **Weekly pages**: kept until you delete them, with **Delete** on the Weeks page or `DELETE /api/weeks/{year}/W{week}/delete`
- **Run history**: run records in `history/` in the data directory that are older than `boxarr.data.history_retention_days` (default 90, range 7–365) are deleted when the next run is saved; each week's latest record is kept
- The retention period is not on the Settings page; set it in the settings file

### Week Information Display

Each weekly page's header shows:

```
🎬 Box Office Week 45, 2024
November 08 - November 10, 2024
Current Settings: 📅 Scheduler ENABLED • 🔘 Auto-add DISABLED - Movies must be manually added
10 TOTAL MOVIES   8 IN RADARR   5 DOWNLOADED   2 NOT IN RADARR
← Previous   📊 Weeks   Next →   🔄 Regenerate
```

The footer shows when the week was last generated, e.g. `Last updated: November 13, 2024 at 11:00 PM`.

## 🎯 Quick Actions

### Adding Movies

For movies not in Radarr:

1. Click **"Add to Radarr"**
2. Confirm the prompt `Add "<title>" to Radarr?`

Boxarr adds the movie, monitored, with the **Default Quality Profile**, in the folder your genre rules pick (see [Genre-Based Root Folders](Genre-Based-Root-Folders)) or else the default **Root Folder**. By default Radarr then searches for it. The page reloads to show the new status.

After the add, Boxarr links the movie in every stored week that lists it, so you don't need to regenerate. The week's chart is not fetched again: its movies, order and region stay as they were stored.

### Upgrading Quality

For movies in Radarr whose quality profile is not the **Upgrade Quality Profile**, when **Quality Upgrade Buttons** is on (Settings) and the Upgrade Quality Profile exists in Radarr:

1. Click **"Upgrade to Ultra-HD"** (the label stays the same whatever your upgrade profile is called)
2. Confirm the prompt
3. Boxarr switches the movie to the Upgrade Quality Profile in Radarr
4. Boxarr asks Radarr to search for the movie

A week just built or rebuilt by **Regenerate**, **Update Week** or **Update Range** picks the cards differently: it compares each movie's profile with the first Radarr profile whose name contains "ultra", "uhd" (in any case) or "2160", and with the Upgrade Quality Profile only when no profile name does. This holds until the week's next status refresh, for example after a scheduled update or **Trigger Now**, with **Refresh Radarr Status** on the Movies page, or when you add a movie the week lists.

## 📊 Box Office Figures

### Box Office Metrics

Boxarr reads these columns from each chart:

| Metric | Description |
|--------|-------------|
| **Weekend Gross** | Gross for the weekend, as that market counts its weekend |
| **Total Gross** | Cumulative earnings |
| **Theaters** | Theater count for that weekend |
| **Weeks** | Weeks in release |

Weekly cards show the weekend gross, and the Movies page shows each movie's weekend gross from the week of its best chart rank (`Best: $…`; the earliest such week on a tie, and with several regions, the highest gross among that week's regions). Total gross, theaters and weeks are stored with the week but not shown on the cards; `GET /api/boxoffice/current` returns total gross and weeks in release (see [API Reference](API-Reference)).

> All figures are in **US dollars**, including every non-domestic box office region — Box Office Mojo reports all of its regional charts in USD.
>
> Boxarr resolves these columns by their header name on the Box Office Mojo chart, so a column added or removed upstream cannot silently shift the values. If the header cannot be read at all, **Total Gross** and **Theaters** are left empty rather than guessed.

## 🔍 Filtering and Sorting

### Filter Options

Control what's displayed:

- **Movies page**: Status (All, Downloaded, Missing, Not in Radarr, Ignored), release Year, a title Search, and 20, 50, 100 or 200 per page
- **Weeks page**: Year buttons, and 10, 20, 50 or 100 per page
- **Weekly page**: with several regions, a tab per region (see [Several Regions on the Weekly Page](#several-regions-on-the-weekly-page))

### Sort Options

There are no sort controls; each page has a fixed order:
- **Weekly page**: chart rank
- **Movies page**: the `Best` gross (the weekend gross from the week of the film's best rank), highest first
- **Weeks page**: newest week first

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

Boxarr shows no download progress: a card turns **Downloaded** once Radarr has the file.

## 📱 Mobile Interface

### Responsive Design

The weekly and Movies pages lay their cards out in a responsive grid: as many 200 px-wide cards as fit on narrow screens, 3 per row from 768 px wide, and 5 per row from 1200 px. Two-column Settings rows stack into one column below 768 px.

## 🎨 Customization Options

### Display Preferences

Configure in **Settings → UI Settings**:

- **Theme**: Light (default), Dark, or Follow System
- **Hide ignored movies**: see [Hiding Ignored Movies](#hiding-ignored-movies)

The number of cards per row depends only on the screen width (see [Responsive Design](#responsive-design)); the `cards_per_row` and `show_descriptions` keys of the settings file have no effect.

### Theme Options

- **☀️ Light**
- **🌙 Dark**
- **💻 Follow System**: follows your system's light or dark preference

The Settings choice is the default. The ☀️, 🌙 and 💻 buttons in the top bar override it in the current browser.

## 📈 Statistics

Boxarr shows these counts:

- **Movies page**: Total Movies, In Radarr, Downloaded, Missing, Not in Radarr and Ignored, across all stored weeks
- **Weekly page**: Total Movies, In Radarr, Downloaded and Not in Radarr for that week
- **Weeks page**: each week's MOVIES and MATCHED counts, and the number of weekly pages

## 🔧 Advanced Features

### Adding Many Movies

Boxarr has no multi-select. To add movies in bulk, turn on **Auto-Add Missing Movies**: each scheduled run, **Trigger Now**, **Update Last Week**, **Regenerate**, **Update Week** and **Update Range** add the missing movies that pass your auto-add filters, up to **Maximum Movies to Add** per update.

### Weekly Data Files

Boxarr has no export function. Each week is stored as JSON, for example `weekly_pages/2025W35.json` in the data directory (`/config` in Docker), and the [API Reference](API-Reference) lists the endpoints that return box office data.

## ✅ Best Practices

### Optimal Usage

1. **Review Weekly**: Check new additions each week
2. **Selective Adding**: Don't auto-add everything
3. **Quality Strategy**: Use different profiles strategically
4. **Storage Management**: Monitor disk usage
5. **Genre Organization**: Use folders effectively

### Maintenance Tips

1. **Clean Old Weeks**: Remove after 3-6 months
2. **Update Posters**: Use **Fix Missing Data** on the Weeks page when it appears
3. **Check Matches**: Verify automatic matching
4. **Monitor Logs**: Watch for fetch errors

## 🆘 Troubleshooting

### Common Issues

| Issue | Solution |
|-------|----------|
| **No data for current week** | Wait for the scheduled update (default Wednesday 23:00) or press **Update Last Week** on the Weeks page |
| **Movies not matching** | Check title variations; **Add to Radarr** links a movie already in your library instead of adding it again |
| **Posters not loading** | Posters are image links from Radarr's movie data. For movies not in Radarr, use **Fix Missing Data** on the Weeks page |
| **Status not updating** | Check Radarr connection, then press **Refresh Radarr Status** on the Movies page |

### Getting Help

- Review [FAQ](FAQ)
- Check [Troubleshooting Guide](Troubleshooting)
- Search [GitHub Issues](https://github.com/iongpt/boxarr/issues)

---

[← Configuration Guide](Configuration-Guide) | [Home](Home) | [FAQ →](FAQ)
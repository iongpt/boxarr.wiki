# Genre-Based Root Folders

Organize your movie library intelligently by automatically placing movies into different folders based on their genres.

## 🎯 Overview

Genre-Based Root Folders allow you to:
- **Separate content** by type (Horror, Family, Documentary)
- **Manage storage** across different drives
- **Control access** to specific content
- **Organize libraries** for multiple users

![Genre Folders Overview](screenshots/genre-folders-overview.png)

## 🚀 Quick Setup

### Enable the Feature

1. Navigate to **Settings → Advanced**
2. Toggle **"Enable Genre-Based Root Folders"**
3. Configure your rules
4. Save settings

![Enable Genre Folders](screenshots/enable-genre-folders.png)

## 📝 Configuration

### Web Interface Setup

Access the configuration at **Settings → Advanced → Genre-Based Root Folders**:

![Genre Folders Config UI](screenshots/genre-folders-ui.png)

### Adding Rules

Click **"Add Rule"** and configure:

| Field | Description | Example |
|-------|-------------|---------|
| **Genres** | One or more genres (comma-separated) | `Horror, Thriller` |
| **Root Folder** | Destination path | `/movies/scary` |
| **Priority** | Order of evaluation (0 = highest) | `0` |

### YAML Configuration

For advanced users, the rules live in `/config/local.yaml`, under `radarr.root_folder_config`:

```yaml
radarr:
  # Fallback when no rule matches (the Root Folder setting)
  root_folder: "/movies/general"

  root_folder_config:
    # Enable/disable the feature
    enabled: true

    # Define your rules (evaluated top to bottom, first match wins)
    mappings:
      # Scary movies go to a separate location
      - genres: ["Horror", "Thriller"]
        root_folder: "/movies/scary"
        priority: 0

      # Family-friendly content
      - genres: ["Animation", "Family"]
        root_folder: "/movies/family"
        priority: 1

      # Educational content
      - genres: ["Documentary"]
        root_folder: "/movies/educational"
        priority: 2

      # Action-packed movies
      - genres: ["Action", "Adventure", "Science Fiction", "Fantasy"]
        root_folder: "/movies/action"
        priority: 3

      # Romantic movies
      - genres: ["Romance", "Drama"]
        root_folder: "/movies/drama"
        priority: 4

      # Comedy
      - genres: ["Comedy"]
        root_folder: "/movies/comedy"
        priority: 5
```

- **Genres** are compared with the movie's genres ignoring case, so use the TMDB names listed below (for example `Science Fiction`, not `Sci-Fi`).
- **Order decides**: `priority` is only the rule's position (0 = first). Saving the setup page renumbers it to match the list order.
- **`root_folder`** must be a root folder in Radarr. If it is not, the movie goes to the default root folder and a WARNING is logged.
- There are no other options, per rule or global. Restart Boxarr after editing the file.

Most examples below show only the `mappings:` list; the ones under **Examples** at the end are complete.

## 🎭 Genre Mappings

### Common Movie Genres

Here are the standard TMDB genres you can use:

| Genre | Description | Typical Movies |
|-------|-------------|----------------|
| **Action** | High energy, stunts | Marvel, Fast & Furious |
| **Adventure** | Exploration, quests | Indiana Jones, Jumanji |
| **Animation** | Animated features | Pixar, Disney, Anime |
| **Comedy** | Humor-focused | Comedies, Rom-coms |
| **Crime** | Criminal activities | Heist films, Noir |
| **Documentary** | Non-fiction | Nature, True crime |
| **Drama** | Serious themes | Oscar winners |
| **Family** | All-ages content | Disney, Dreamworks |
| **Fantasy** | Magical elements | Harry Potter, LOTR |
| **History** | Historical events | Period pieces |
| **Horror** | Scary content | Halloween, The Conjuring |
| **Music** | Musical focus | Musicals, Concerts |
| **Mystery** | Puzzles, whodunits | Detective stories |
| **Romance** | Love stories | Rom-coms, Dramas |
| **Science Fiction** | Futuristic/tech | Star Wars, Star Trek |
| **TV Movie** | Made for TV | TV specials |
| **Thriller** | Suspenseful | Psychological thrillers |
| **War** | Military conflicts | War films |
| **Western** | Old West setting | Cowboys |

## 🔄 How It Works

### Rule Evaluation Process

```mermaid
graph TD
    A[New Movie to Add] --> B{Genre Rules Enabled?}
    B -->|No| C[Use Default Root Folder]
    B -->|Yes| D[Get Movie Genres from TMDB]
    D --> E[Evaluate Next Rule, Top to Bottom]
    E --> F{Rule Match?}
    F -->|Yes| G[Use Matched Folder]
    F -->|No| H{More Rules?}
    H -->|Yes| E
    H -->|No| C
    G --> I[Add to Radarr]
    C --> I
```

### Priority System

Rules are evaluated top to bottom, and the first rule that matches any of the movie's genres wins. `priority` is the rule's position (0 = first); reorder rules with the up/down buttons on the setup page, or by moving them in the list:

![Priority Evaluation](screenshots/priority-evaluation.png)

**Example Movie:** "The Conjuring" with genres [Horror, Thriller]

```yaml
mappings:
  - genres: ["Mystery"]      # Priority 0 - Skipped
    root_folder: "/movies/mystery"

  - genres: ["Horror"]        # Priority 1 - MATCHED! ✓
    root_folder: "/movies/horror"

  - genres: ["Thriller"]      # Priority 2 - Not evaluated
    root_folder: "/movies/thriller"
```

**Result:** Movie goes to `/movies/horror`

## 📋 Use Cases

### Family Media Server

Separate adult content from family-friendly:

```yaml
mappings:
  # Kids can access this
  - genres: ["Animation", "Family", "Adventure"]
    root_folder: "/media/kids"
    priority: 0

  # Teens section
  - genres: ["Action", "Comedy", "Romance"]
    root_folder: "/media/teens"
    priority: 1

  # Adult content
  - genres: ["Horror", "Thriller", "Crime"]
    root_folder: "/media/adults"
    priority: 2
```

### Multi-Drive Setup

Distribute across different storage devices:

```yaml
mappings:
  # 4K content on SSD
  - genres: ["Action", "Science Fiction", "Adventure"]
    root_folder: "/ssd/movies"
    priority: 0

  # Large files on NAS
  - genres: ["Documentary"]
    root_folder: "/nas/documentaries"
    priority: 1

  # Everything else goes to the Root Folder setting (radarr.root_folder), e.g. /hdd/movies
```

### Language/Region Organization

Organize by content origin:

```yaml
mappings:
  # Anime and Asian cinema
  - genres: ["Animation"]
    root_folder: "/movies/anime"
    priority: 0

  # Bollywood
  - genres: ["Music", "Romance", "Drama"]
    root_folder: "/movies/bollywood"
    priority: 1

  # European cinema
  - genres: ["Drama", "History"]
    root_folder: "/movies/european"
    priority: 2
```

## ⚙️ Advanced Configuration

### Conditional Rules

A rule matches when the movie has **any** of its genres; there is no option to require all of them. A horror comedy therefore goes to whichever rule listing Horror or Comedy comes first:

```yaml
mappings:
  - genres: ["Horror"]       # A horror comedy matches here first
    root_folder: "/movies/horror"
    priority: 0

  - genres: ["Comedy"]
    root_folder: "/movies/comedy"
    priority: 1
```

### Storage Balancing

Distribute based on expected file sizes. Rules match on genre only; there is no quality condition:

```yaml
mappings:
  # High-bitrate action movies
  - genres: ["Action", "Science Fiction"]
    root_folder: "/large-storage/movies"
    priority: 0

  # Smaller files
  - genres: ["Comedy", "Romance"]
    root_folder: "/small-storage/movies"
    priority: 1
```

### User-Specific Libraries

Different folders for different Plex/Jellyfin libraries:

```yaml
mappings:
  # Mom's movies
  - genres: ["Romance", "Drama", "Comedy"]
    root_folder: "/movies/mom"

  # Dad's movies
  - genres: ["Action", "War", "Western"]
    root_folder: "/movies/dad"

  # Kids' movies
  - genres: ["Animation", "Family"]
    root_folder: "/movies/kids"
```

## 🔍 Monitoring and Logs

### Decision Logging

A genre-mapped folder is logged at INFO. The default-folder decision is logged at DEBUG, so enable debug logging to see every decision: set `log_level` at the top level of `/config/local.yaml` (or set `BOXARR_LOG_LEVEL=DEBUG` in the environment) and restart:

```yaml
log_level: "DEBUG"
```

View logs at `/config/logs/boxarr.log`:

```
INFO: Using genre-mapped root folder for Dune (genres: Science Fiction, Adventure): /movies/scifi
WARNING: Genre-mapped root folder /movies/scary not available in Radarr, falling back to default
DEBUG: Using default root folder for Unknown: /movies/general
```

See [Troubleshooting](Troubleshooting#enable-debug-logging) for every way to set the log level and which one wins.

### Statistics

View folder distribution in the dashboard:

![Folder Statistics](screenshots/folder-stats.png)

## 🚨 Troubleshooting

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| **Movies going to wrong folder** | Rule priority incorrect | Reorder rules, check priority |
| **Folder not found in Radarr** | Path doesn't exist | Add root folder to Radarr first |
| **No genre information** | TMDB lookup failed | Check internet, retry manual add |
| **All movies to default** | Rules not matching | Check genre spelling, enable logging |

### Validation

Test your configuration:

1. **Dry Run Mode**: Test without adding movies
2. **Check Logs**: Enable debug logging
3. **Manual Test**: Add one movie manually
4. **Verify Paths**: Ensure folders exist in Radarr

### Rule Testing

Use the test interface:

![Rule Testing](screenshots/rule-testing.png)

1. Enter movie genres
2. Click "Test Rules"
3. See which folder would be selected
4. Adjust rules as needed

## 🎯 Best Practices

### Organization Tips

1. **Start Simple**: Begin with 3-4 basic rules
2. **Use Priority Wisely**: Most specific rules first
3. **Plan Storage**: Consider drive space per genre
4. **Document Rules**: Comment your configuration
5. **Regular Review**: Adjust based on usage

### Performance Considerations

- **Rule Count**: Keep under 20 rules
- **Genre Lists**: Minimize genres per rule
- **Path Validation**: Cache folder checks
- **Logging**: Disable debug in production

### Maintenance

1. **Review Monthly**: Check folder distribution
2. **Clean Up**: Remove unused rules
3. **Update Paths**: When storage changes
4. **Backup Config**: Before major changes

## 📚 Examples

### Minimal Setup

Just separate kids content:

```yaml
radarr:
  root_folder: "/movies/general"
  root_folder_config:
    enabled: true
    mappings:
      - genres: ["Animation", "Family"]
        root_folder: "/movies/kids"
```

### Complex Setup

Full organization system:

```yaml
radarr:
  root_folder: "/media/movies"
  root_folder_config:
    enabled: true
    mappings:
      # Premium content
      - genres: ["Action", "Science Fiction"]
        root_folder: "/nvme/movies-4k"
        priority: 0

      # Restricted content
      - genres: ["Horror", "Thriller"]
        root_folder: "/secure/adult-movies"
        priority: 1

      # Educational
      - genres: ["Documentary"]
        root_folder: "/nas/educational"
        priority: 2

      # Kids
      - genres: ["Animation", "Family"]
        root_folder: "/shared/kids"
        priority: 3

      # Archive
      - genres: ["History"]
        root_folder: "/archive/historical"
        priority: 4
```

A rule sets only the folder: it has no quality profile, age-rating or other options.

## 🔗 Related Features

- **[Auto-Add Movies](Auto-Add-Movies)**: Works with genre folders
- **[Quality Profiles](Quality-Profiles)**: Per-genre quality settings
- **[Advanced Filters](Advanced-Filters)**: Genre-based filtering
- **[API Reference](API-Reference)**: Programmatic folder management

## 🆘 Getting Help

- Check [FAQ](FAQ#genre-folders)
- Review [Troubleshooting](Troubleshooting#folders)
- Ask in [Discussions](https://github.com/iongpt/boxarr/discussions)
- Report [Issues](https://github.com/iongpt/boxarr/issues)

---

[← Auto-Add Movies](Auto-Add-Movies) | [Home](Home) | [Advanced Filters →](Advanced-Filters)
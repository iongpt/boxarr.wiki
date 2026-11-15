# Genre-Based Root Folders

Organize your movie library intelligently by automatically placing movies into different folders based on their genres.

## 🎯 Overview

Genre-Based Root Folders allow you to:
- **Separate content** by type (Horror, Family, Documentary)
- **Manage storage** across different drives
- **Control access** to specific content
- **Organize libraries** for multiple users

The rules apply to every movie Boxarr adds to Radarr, whether from the **Add to Radarr** button or by auto-add.

## 🚀 Quick Setup

### Enable the Feature

1. Open **Settings** and expand **Advanced Settings** at the bottom of the page
2. Tick **Enable Genre-Based Organization**
3. Add your rules
4. Click **Save Configuration**

## 📝 Configuration

### Web Interface Setup

The controls are under **Settings → Advanced Settings → Genre-Based Root Folders (Optional)**. The **Add New Rule** and **Active Rules** panels appear once **Enable Genre-Based Organization** is ticked.

### Adding Rules

In **Add New Rule**, pick the genres and the folder, then click **+ Add Rule**:

| Field | Description | Example |
|-------|-------------|---------|
| **Select Genres** | One or more genres from the list (hold Ctrl or Cmd to select several) | `Horror`, `Thriller` |
| **Target Folder** | One of Radarr's root folders; ↻ reloads the list | `/movies/scary` |

A new rule goes to the bottom of **Active Rules**, which shows each rule's genres, target folder and priority (its position, 0 = top). Use ↑ and ↓ to reorder rules and ✕ to remove one. Nothing is stored until you click **Save Configuration**.

A save that leaves no rules at all keeps the rules already stored. To stop using every rule, untick **Enable Genre-Based Organization** and save. To delete them all, remove the entries under `mappings:` in `/config/local.yaml` and restart.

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
- **`root_folder`** must be a root folder in Radarr, written exactly as Radarr lists it (the **Target Folder** list shows them). If it is not, the movie goes to the default root folder and a WARNING is logged.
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
    B -->|Yes| D[Get Movie Genres from the TMDB Lookup via Radarr]
    D --> E[Evaluate Next Rule, Top to Bottom]
    E --> F{Rule Match?}
    F -->|Yes| J{Folder Is a Radarr Root Folder?}
    J -->|Yes| G[Use Matched Folder]
    J -->|No - WARNING logged| C
    F -->|No| H{More Rules?}
    H -->|Yes| E
    H -->|No| C
    G --> I[Add to Radarr]
    C --> I
```

### Priority System

Rules are evaluated top to bottom, and the first rule that matches any of the movie's genres wins. `priority` is the rule's position (0 = first); reorder rules with the up/down buttons on the setup page, or by moving them in the list:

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

Separate adult content from family-friendly. The adult rule comes first: a rule matches any one of the movie's genres, so with the kids rule first a horror adventure would land in `/media/kids`.

```yaml
mappings:
  # Adult content
  - genres: ["Horror", "Thriller", "Crime"]
    root_folder: "/media/adults"
    priority: 0

  # Kids can access this
  - genres: ["Animation", "Family", "Adventure"]
    root_folder: "/media/kids"
    priority: 1

  # Teens section
  - genres: ["Action", "Comedy", "Romance"]
    root_folder: "/media/teens"
    priority: 2
```

### Multi-Drive Setup

Distribute across different storage devices:

```yaml
mappings:
  # Action, sci-fi and adventure on the SSD
  - genres: ["Action", "Science Fiction", "Adventure"]
    root_folder: "/ssd/movies"
    priority: 0

  # Large files on NAS
  - genres: ["Documentary"]
    root_folder: "/nas/documentaries"
    priority: 1

  # Everything else goes to the Root Folder setting (radarr.root_folder), e.g. /hdd/movies
```

## ⚙️ Advanced Configuration

### Movies With Several Genres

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
2026-11-11 23:00:41,512 - src.core.root_folder_manager - INFO - Using genre-mapped root folder for Dune (genres: Science Fiction, Adventure): /movies/scifi
2026-11-11 23:00:44,087 - src.core.root_folder_manager - WARNING - Genre-mapped root folder /movies/scary not available in Radarr, falling back to default
2026-11-11 23:00:44,088 - src.core.root_folder_manager - DEBUG - Using default root folder for Smile 2: /movies/general
```

See [Troubleshooting](Troubleshooting#enable-debug-logging) for every way to set the log level and which one wins.

## 🚨 Troubleshooting

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| **Movies going to wrong folder** | An earlier rule matches one of the movie's other genres | Move the right rule up (↑ on the setup page, or earlier in the YAML list) |
| **Folder not found in Radarr** | The rule's path is not a Radarr root folder | Add the root folder to Radarr first, and use the path exactly as Radarr lists it |
| **No genre information** | The TMDB lookup returned no genres for the movie | The movie goes to the default root folder; move it in Radarr if needed |
| **All movies to default** | Feature not enabled, or rules not matching | Check that **Enable Genre-Based Organization** is ticked, check genre spelling, enable debug logging |

### Validation

Test your configuration:

1. **Check Logs**: Enable debug logging
2. **Manual Test**: Add one movie with **Add to Radarr**
3. **Verify Paths**: Make sure each rule's folder appears in the **Target Folder** dropdown, which lists Radarr's root folders. **Active Rules** marks a missing folder with ⚠, but only once the list has been redrawn after the folders have loaded (for example after you add or move a rule). Right after the page loads, a missing ⚠ proves nothing

### Checking Rules With the API

The setup page has no way to test rules. To see which folder a list of genres maps to, ask the API:

```bash
curl -X POST http://localhost:8888/api/movies/root-folders/suggest \
  -H 'Content-Type: application/json' \
  -d '["Horror", "Thriller"]'
```

```json
{ "suggested": "/movies/scary", "default": "/movies/general", "reason": "genre_mapping" }
```

`suggested` is `null` (with `"reason": "no_mapping"`) when no rule matches, when the matching rule's folder is the default one, or when the feature is off. It uses the rules Boxarr is running with (restart after editing the file by hand) and does not check that the folder exists in Radarr.

## 🎯 Best Practices

### Organization Tips

1. **Start Simple**: Begin with 3-4 basic rules
2. **Order Matters**: Put the most specific rules first
3. **Plan Storage**: Consider drive space per genre
4. **Document Rules**: Keep notes outside `local.yaml`; saving from the setup page rewrites the file and drops YAML comments
5. **Regular Review**: Adjust based on usage

### Maintenance

1. **Review Monthly**: Check that new movies landed in the folders you expected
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

A rule sets only the folder: it has no quality profile, age-rating or other options. It matches on genre only, not on language or country; the auto-add [Language Filter](Configuration-Guide#language-filter) can skip movies by original language.

## 🔗 Related Features

- **[Auto-Add Missing Movies](Configuration-Guide#auto-add-missing-movies)**: Auto-added movies use the genre rules too
- **[Genre Filter](Configuration-Guide#filter-settings)**: Skip movies by genre when auto-adding
- **[API Reference](API-Reference#root-folder-helpers)**: List Radarr's root folders and test a genre list

## 🆘 Getting Help

- Check the [FAQ](FAQ) (Genre Folders Questions)
- Review [Troubleshooting](Troubleshooting) (Genre Folder Issues)
- Ask in [Discussions](https://github.com/iongpt/boxarr/discussions)
- Report [Issues](https://github.com/iongpt/boxarr/issues)

---

[← Configuration Guide](Configuration-Guide) | [Home](Home)
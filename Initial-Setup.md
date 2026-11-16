# Initial Setup

Quick start guide to get Boxarr connected to your Radarr instance.

## Prerequisites

Before starting, you'll need:
- Radarr URL (e.g., `http://192.168.1.100:7878`)
- Radarr API Key (found in Radarr → Settings → General → Security)

## Setup Steps

### 1. Access Boxarr

Navigate to `http://your-server:8888/setup` in your browser. Until Radarr is configured, `http://your-server:8888` redirects there too.

### 2. Connect to Radarr

In the **Radarr Connection** section:

1. **Enter your Radarr URL** - Include protocol and port (e.g., `http://192.168.1.100:7878`). A fresh install prefills `http://localhost:7878`; inside a Docker container `localhost` is the Boxarr container itself, so use an address the container can reach, such as the host's IP or the Radarr container's name on a shared Docker network.
2. **Paste your Radarr API Key** - 32-character key from Radarr settings
3. **Click "Test Connection"** - A successful test shows the **Radarr Settings** section with the root folder and quality profile lists filled in, and enables **Save Configuration**. Under the button the page shows "✓ Connected successfully!", or "✗" and the reason the test failed, such as Radarr refusing the API key (since v2.2.1; earlier versions showed no text, only a greyed-out Save).

### 3. Configure Quality Settings

After a successful test, the **Radarr Settings** section shows:

1. **Select Root Folder** - Choose where movies will be stored
2. **Choose Default Quality Profile** - Profile for new movies (e.g., HD-1080p)
3. **Set Upgrade Quality Profile** (Optional) - Higher quality for manual upgrades (e.g., Ultra-HD)

### 4. Save and Start

The same page also holds the automation, UI and advanced settings, and they are saved together. On a fresh install **Enable Automatic Updates** is on (Wednesday, 11:00 PM) and **Auto-Add Missing Movies** is ticked, so every update adds charting movies that are missing from Radarr (at most **Maximum Movies to Add** per run, 10 by default). Untick it before saving if you would rather add movies yourself.

Click **"Save Configuration"** at the bottom of the page. Boxarr writes `local.yaml` in its data directory (`/config` in Docker) and opens the Weeks page (**Boxarr Dashboard**).

Saving does not fetch box office data. Click **Update Last Week** (or **Fetch Last Week's Data** while the page is empty) to load the latest weekend now, or wait for the scheduled update.

## Next Steps

- **Browse Movies** - `http://your-server:8888` opens **Movie Overview** (**Movies** in the menu); **Weeks** lists each weekly report
- **Manual Operations** - Use **Add to Radarr** and the upgrade button on the movie cards, on the Movies page or on a week's page
- **Advanced Configuration** - See [Configuration Guide](Configuration-Guide) for all settings including automation, filters, and scheduling

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Radarr not reachable | Verify Radarr is running and accessible |
| Wrong API key | Double-check the key from Radarr settings |
| No quality profiles | Ensure profiles exist in Radarr |
| Save Configuration is greyed out | Run **Test Connection** until it succeeds. On a new setup, and after you change the URL or API key, Save stays disabled until a test passes |

For detailed configuration options, see the [Configuration Guide](Configuration-Guide).

---

[← Installation Guide](Installation-Guide) | [Home](Home) | [Configuration Guide →](Configuration-Guide)
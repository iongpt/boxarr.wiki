# Initial Setup

Quick start guide to get Boxarr connected to your Radarr instance.

## Prerequisites

Before starting, you'll need:
- Radarr URL (e.g., `http://192.168.1.100:7878`)
- Radarr API Key (found in Radarr → Settings → General → Security)

## Setup Steps

### 1. Access Boxarr

Navigate to `http://your-server:8888/setup` in your browser.

### 2. Connect to Radarr

1. **Enter your Radarr URL** - Include protocol and port (e.g., `http://192.168.1.100:7878`)
2. **Paste your Radarr API Key** - 32-character key from Radarr settings
3. **Click "Test Connection"** - Green status confirms successful connection

### 3. Configure Quality Settings

After successful connection:

1. **Select Root Folder** - Choose where movies will be stored
2. **Choose Default Quality Profile** - Profile for new movies (e.g., HD-1080p)
3. **Set Upgrade Quality Profile** (Optional) - Higher quality for manual upgrades (e.g., Ultra-HD)

### 4. Save and Start

Click **"Save Configuration"** at the bottom of the page.

That's it! Boxarr will fetch current box office data and display it on the dashboard.

## Next Steps

- **View Dashboard** - See current box office movies at `http://your-server:8888`
- **Manual Operations** - Add missing movies or upgrade quality from the dashboard
- **Advanced Configuration** - See [Configuration Guide](Configuration-Guide) for all settings including automation, filters, and scheduling

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Connection refused | Verify Radarr is running and accessible |
| Invalid API key | Double-check the key from Radarr settings |
| No quality profiles | Ensure profiles exist in Radarr |

For detailed configuration options, see the [Configuration Guide](Configuration-Guide).

---

[← Installation Guide](Installation-Guide) | [Home](Home) | [Configuration Guide →](Configuration-Guide)
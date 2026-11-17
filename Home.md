# Welcome to Boxarr Wiki

<div align="center">
  <img src="screenshots/boxar-logo.png" alt="Boxarr Logo" width="200"/>
  
  **Automatically track and add trending box office movies to your Radarr library**
  
  [![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
  [![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
  [![Docker](https://img.shields.io/badge/docker-ready-brightgreen.svg)](https://www.docker.com/)
</div>

---

## 🎬 What is Boxarr?

Boxarr is your automated bridge between the box office and your media library. It monitors weekly box office charts and seamlessly integrates trending movies into your Radarr instance, ensuring your collection always has what people want to watch.

![Dashboard Overview](screenshots/dashboard.png)

## 🚀 Quick Links

### Getting Started
- **[📦 Installation Guide](Installation-Guide)** - Get Boxarr up and running
- **[⚙️ Initial Setup](Initial-Setup)** - Configure your first connection

### Core Features
- **[📊 Box Office Tracking](Box-Office-Tracking)** - How weekly tracking works
- **[🔄 Radarr Integration](Configuration-Guide#radarr-connection)** - Seamless library management
- **[🤖 Auto-Add Movies](Configuration-Guide#automation-settings)** - Automated movie additions
- **[🗂️ Genre-Based Root Folders](Genre-Based-Root-Folders)** - Smart content organization

### Configuration
- **[⚙️ Configuration Guide](Configuration-Guide)** - All settings explained
- **[🔐 Authentication](Authentication)** - Optional sign-in, API key and widget token
- **[📅 Scheduler Settings](Configuration-Guide#automation-settings)** - Automation configuration
- **[🎬 Quality Profiles](Configuration-Guide#quality-settings)** - Managing video quality
- **[🔍 Advanced Filters](Configuration-Guide#filter-settings)** - Fine-tune what gets added

### Advanced Topics
- **[🔧 Reverse Proxy Setup](Reverse-Proxy-Setup)** - Run behind nginx/traefik
- **[🔌 API Reference](API-Reference)** - REST API documentation
- **[🐳 Docker Setup](Installation-Guide#-docker-installation-recommended)** - Container configuration
- **[🔧 Troubleshooting](Troubleshooting)** - Diagnostics and debugging

### Help & Support
- **[❓ FAQ](FAQ)** - Frequently asked questions
- **[🔧 Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[🤝 Contributing](Contributing)** - Help improve Boxarr

## 📸 Visual Tour

<table>
  <tr>
    <td align="center">
      <img src="screenshots/overview.png" width="400"/>
      <br>
      <b>Movie Overview</b>
    </td>
    <td align="center">
      <img src="screenshots/last-week.png" width="400"/>
      <br>
      <b>Weekly Box Office View</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="screenshots/setup.png" width="400"/>
      <br>
      <b>Setup Page</b>
    </td>
    <td align="center">
      <img src="screenshots/dashboard-light.png" width="400"/>
      <br>
      <b>Light Theme Dashboard</b>
    </td>
  </tr>
</table>

## 🌟 Key Features at a Glance

| Feature | Description |
|---------|-------------|
| **📊 Weekly Tracking** | Automatically fetches the top box office movies every week (default 10 per region) |
| **🎯 Smart Matching** | Intelligently matches titles between Box Office Mojo and Radarr |
| **⚡ Auto-Add** | Automatically adds trending movies with customizable filters |
| **🗂️ Genre Folders** | Organize movies into different folders based on genre |
| **📱 Responsive UI** | Beautiful interface that works on all devices |
| **🔄 Quality Management** | Upgrade a movie to your upgrade quality profile from its card |
| **📅 Scheduled Updates** | Set it and forget it - runs on your schedule |
| **🚫 Ignore List** | Per-movie exclusion from auto-add |
| **🌍 Box Office Regions** | Track up to 5 Box Office Mojo weekend charts at once, domestic or international, merged into one list per week with a tab per region (Box Office Mojo reports every region in USD) |
| **🔗 IMDb Matching** | High-confidence matching via IMDb IDs from Box Office Mojo |
| **🏷️ Auto-Tagging** | Automatically tag Boxarr-added movies in Radarr |
| **🔌 REST API** | Full API for integration and automation |
| **🔐 Optional Sign-in** | A login page, or your reverse proxy's sign-in, plus an API key for scripts (since v2.4.0) |

## 📋 Prerequisites

Before installing Boxarr, ensure you have:

- ✅ **Radarr v3.0+** installed and configured
- ✅ **Docker** (recommended) or Python 3.10+
- ✅ Network access to Box Office Mojo
- ✅ Free disk space for the application and its data

## 🎯 Perfect For

- **🏠 Home Media Servers** - Keep your Plex/Jellyfin library current
- **👨‍👩‍👧‍👦 Family Sharing** - Automatically add what everyone wants to watch
- **🎬 Movie Enthusiasts** - Never miss a trending film
- **⚙️ Automation Lovers** - Set it once, enjoy forever

## 📚 Documentation Structure

This wiki is organized to help you find information quickly:

- **Installation & Setup** - Get started from scratch
- **Features** - Deep dive into each capability
- **Configuration** - Customize every aspect
- **Advanced** - Power user features
- **Support** - Help when you need it

## 🆘 Need Help?

- 💬 [GitHub Discussions](https://github.com/iongpt/boxarr/discussions) - Community support
- 🐛 [Issue Tracker](https://github.com/iongpt/boxarr/issues) - Report bugs
- 📖 [FAQ](FAQ) - Quick answers to common questions

## 🚦 Getting Started

Ready to automate your movie library? Start here:

1. **[Choose your installation method](Installation-Guide)** - Docker or manual
2. **[Complete the setup page](Initial-Setup)** - Connect to Radarr
3. **[Configure your preferences](Configuration-Guide)** - Customize behavior
4. **[Enjoy automated updates](Box-Office-Tracking)** - Sit back and relax!

---

<div align="center">
  Made with ❤️ for the self-hosting community
  
  [Report Issue](https://github.com/iongpt/boxarr/issues) • [Request Feature](https://github.com/iongpt/boxarr/discussions) • [Star on GitHub](https://github.com/iongpt/boxarr)
</div>
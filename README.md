<p align="center">
  <img src="logo.png" width="200" alt="Metal Release Radar Logo">
</p>
<h1 align="center">🤘 Metal Release Radar</h1>
<p align="center"><strong>Never miss a new release from your favorite artists.</strong></p>
<hr>

**Current version: v2.7 — Interactive Server Settings (Beta)**

Metal Release Radar is an independently operated Discord application that tracks music releases and delivers notifications directly to your Discord server. Originally created with metal, metalcore, post-hardcore, and Christian metal fans in mind, it supports artists across all genres.

**Built for metalheads. Designed for every music lover.**

## 🚀 Add to Discord

[**Invite Metal Release Radar to your Discord server**](https://discord.com/oauth2/authorize?client_id=1578455675229569227)

Free to use. No dedicated computer or streaming subscription required to use the bot.

## 🎸 Features

- Automatic album, EP, and single release notifications
- Independent server watchlists and configurable notification channels
- Artist autocomplete, improved word-prefix matching, and automatic selection of single exact matches
- Persistent search queue, live onboarding updates, and automatic initial release synchronization
- Bulk addition and confirmed bulk removal of up to ten artists per submission
- Immediate removal for uniquely matched artists
- Paginated artist lists and interactive discography browsing with release filters
- Latest release lookup, artwork, track counts, and genre information
- Interactive settings with pause, resume, refresh, and manual release checks
- Cached artist profiles, releases, searches, and streaming links
- Duplicate prevention, historical notification safeguards, and API quota protection
- Encrypted temporary onboarding tokens and automatic session expiration
- Daily cleanup of eligible artist caches after at least 30 days without tracking by any server, when enabled
- Cloud-hosted architecture

## 🎧 Streaming Platforms

- 🎵 Apple Music
- 🟢 Spotify
- 🔴 YouTube Music
- 💎 Tidal

Apple Music is the primary release information source. Smart Links powered by [MusicLink](https://musiclink.one/) provide direct album links when matching results are available. Search links are used as fallbacks. All four platforms are offered without requiring a platform preference.

## ⚙️ Getting Started

1. Invite Metal Release Radar to your Discord server.
2. Create a dedicated music release channel.
3. Grant the bot View Channel, Send Messages, and Embed Links permissions in that channel.
4. Run `/setup` in the notification channel.
5. Use `/add` or `/bulkadd` to start tracking artists.
6. Use `/pending` to review ambiguous artist matches if needed.
7. Wait for automatic synchronization, then use `/latest` or `/discography` to browse releases.

Daily release scans run automatically. `/check` requests an optional manual scan, subject to a shared 15-minute cooldown.

## 💬 Discord Commands

| Command | Description |
|---|---|
| `/status` | Check application status |
| `/setup` | Configure the notification channel |
| `/add` | Search for and track an artist |
| `/bulkadd` | Add up to ten artists, one per line |
| `/pending` | Review or dismiss pending searches |
| `/remove` | Remove an artist; select a profile if ambiguous |
| `/bulkremove` | Select up to ten artists across pages and confirm removal |
| `/artists` | Browse the paginated watchlist |
| `/latest` | View the latest synchronized release |
| `/discography` | Browse cached releases by category |
| `/settings` | View settings and manage notifications or request a scan |
| `/check` | Request a manual release scan |
| `/help` | Display available commands |

Management actions require Manage Server or Administrator permissions. Most commands are used in the configured notification channel.

## 🔍 Artist Discovery

Select cached artists from autocomplete or search by name or Apple Music artist URL. New searches are processed in the background. Single exact matches can be selected automatically; ambiguous matches require review. Live onboarding messages update for up to 14 minutes, with `/pending` available as a fallback. Release synchronization may take additional time.

## 🔔 Notifications and Settings

Each server maintains its own watchlist and notification settings. Notifications include release information and streaming links. Persistent delivery tracking helps prevent duplicate announcements, but delivery is not guaranteed.

Pausing notifications does not stop release synchronization, artist management, or browsing. Resuming suppresses older releases, including releases dated on the resume date, to avoid a backlog. An already in-flight notification may still arrive after pausing. Manual scans use the existing shared cooldown.

## 🧹 Cache Retention

Removing an artist removes that server's watchlist entry and associated notification records. Shared artist caches are retained while any server tracks the artist. When automatic cleanup is enabled, eligible artist profiles, mappings, cached releases, and synchronization records can be removed after at least 30 days untracked. Re-adding an artist resets retention. Active searches, onboarding, or synchronization can delay cleanup. Shared streaming links are retained separately.

## 📄 Privacy, Terms, and Support

- [Privacy Policy](https://github.com/simplybass/metal-release-radar-legal/blob/main/PRIVACY.md)
- [Terms of Service](https://github.com/simplybass/metal-release-radar-legal/blob/main/TERMS.md)
- [Official project and support repository](https://github.com/simplybass/metal-release-radar-legal)

Metal Release Radar is in beta. Release coverage, metadata accuracy, and service availability are not guaranteed. It is not affiliated with the supported streaming platforms or Discord.

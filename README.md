## Current Version

**v2.9.1 — Closed Beta**

## Community Artist Management

Server administrators can configure an optional Radar Member role, allowing trusted community members to contribute to their server's music watchlist without granting administrative Discord permissions.

### Available Commands

| Command | Description | Access |
|---|---|---|
| /help | View available commands | Everyone |
| /status | Check application status | Everyone |
| /artists | View tracked artists | Everyone |
| /latest | View an artist's latest release | Everyone |
| /discography | Browse cached releases | Everyone |
| /add | Add an artist | Radar Member / Admin |
| /bulkadd | Add up to 10 artists | Radar Member / Admin |
| /pending | Manage pending artist searches | Radar Member / Admin |
| /remove | Remove an artist | Admin |
| /bulkremove | Remove multiple artists | Admin |
| /check | Request a release scan | Admin |
| /backfill | Request historical notifications | Admin |
| /settings | View or manage server configuration | Admin controls restricted |
| /setup | Configure the notification channel | Admin |

## Radar Member Setup

1. Create a Discord role for trusted members.
2. No elevated Discord permissions are required.
3. Run `/settings` in the configured notification channel.
4. Select Configure Radar Member role.
5. Choose the desired role.
6. Assign the role to trusted members.
7. Ensure Discord application command permissions allow the role to use `/add`, `/bulkadd` and `/pending`.

Members can manage their own pending artist searches. Artist removal remains restricted to administrators.

## Discussion Channel

Administrators can configure an optional discussion channel through `/settings`.

This allows members to browse music and authorized members to add artists without cluttering the automatic release notification channel.

**Stay loud. Never miss a release. 🤘**

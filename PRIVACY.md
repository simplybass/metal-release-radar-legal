# Privacy Policy — Metal Release Radar

**Effective date: December 6, 2026**

**Last updated: December 8, 2026**

## 1. Introduction

Metal Release Radar is an independently operated Discord application created by simplybass to provide automated music release notifications, artist tracking, and music release discovery.

## 2. Information Collected

The application stores information necessary for its functionality, including Discord server and notification channel IDs, tracked artists and identifiers, server configuration and notification preferences, release history, notification delivery records, cached music metadata and streaming links, pending search requests, synchronization status, and cache retention timestamps.

Discord interaction information, including user IDs and permissions, is processed to respond to commands and verify authorization.

Single and bulk artist onboarding temporarily store interaction IDs, user IDs, server IDs, channel IDs, artist search or selection information, encrypted interaction tokens, processing status, and expiration timestamps. Bulk removal sessions temporarily store session identifiers, server, user and channel IDs, selected artist identifiers, and expiration timestamps.

The application does not intentionally collect private messages, passwords, payment information, or personal listening history.

## 3. How Information Is Used

Information is used to maintain server watchlists and settings, deliver and manage notifications, help prevent duplicate announcements, process commands, discover and verify artists, synchronize and browse release catalogs, update onboarding responses, manage bulk selections, perform cache maintenance, and troubleshoot application reliability.

Application data is not sold or used for advertising.

## 4. Third-Party Services

Metal Release Radar relies on Discord, Cloudflare Workers and D1, GitHub Actions, the Apple iTunes Search API, and the MusicLink API. These services may process information according to their respective privacy policies.

Artist search terms, artist identifiers, and release information may be transmitted to external services as necessary to provide functionality. Discord receives command responses and notification content. Following streaming links may take users to services governed by their own privacy policies.

## 5. Data Storage and Security

Application data is stored using Cloudflare D1. Authentication credentials are maintained using protected environment secrets. Temporary onboarding interaction tokens are encrypted using AES-256-GCM, with the encryption key stored separately as a protected environment secret. These tokens are used to update Discord responses during onboarding.

Discord request signature verification, permission checks, and server-scoped access controls help prevent unauthorized access. Reasonable measures are taken to protect application data, but no online service can guarantee absolute security.

## 6. Data Retention and Deletion

Information may be retained as necessary to provide functionality, maintain release history, and troubleshoot issues.

- Single and bulk onboarding records are configured to expire after 14 minutes. Expired records are removed through background processing and may be removed earlier where supported.
- Bulk removal sessions are configured to expire after 15 minutes and are removed through background processing or upon completion or cancellation.
- Pending searches may remain stored until completed or dismissed.
- Removing an artist from a server removes its watchlist entry and associated notification queue and seen-release records. Shared music caches may remain available.
- When automatic cache cleanup is enabled, eligible artist profiles, mappings, cached releases, and synchronization records may be deleted after at least 30 days without being tracked by any server. The period begins when untracked status is recorded. Re-adding an artist resets retention. Active searches, onboarding, synchronization, and processing limits may delay deletion.
- Shared streaming links and search metadata are retained separately and are not subject to the same artist cache deletion schedule.

Removing the application from a Discord server does not automatically delete all associated stored data. Server administrators may request deletion of server-specific data by contacting the developer. Shared metadata needed by other servers may be retained. Third-party logs and infrastructure backups may be subject to separate retention policies.

## 7. Changes to This Policy

This policy may be updated as application functionality changes. The latest version will be available through the project's GitHub repository.

## 8. Contact

For privacy questions or data deletion requests, contact the developer through the project's GitHub repository:

https://github.com/simplybass/metal-release-radar-legal

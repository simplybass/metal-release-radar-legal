# Privacy Policy — Metal Release Radar

**Effective date: December 6, 2026**

**Last updated: December 7, 2026**

## 1. Introduction

Metal Release Radar is an independently operated Discord application created by simplybass to provide automated music release notifications, artist tracking, and music release discovery.

## 2. Information Collected

Metal Release Radar stores information necessary to provide its functionality, including:

- Discord server IDs
- Notification channel IDs
- Tracked artists and artist identifiers
- Server configuration settings
- Music release history
- Notification delivery records
- Cached music metadata and streaming links
- Pending artist search requests
- Artist release synchronization status

The application processes Discord interaction information, including user IDs and permissions, to respond to commands and verify authorization.

For live artist onboarding, the application temporarily stores Discord interaction IDs, user IDs, server IDs, channel IDs, artist search information, encrypted interaction tokens, processing status, and expiration timestamps.

The application does not intentionally collect private messages, passwords, payment information, or personal listening history.

## 3. How Information Is Used

Information is used to:

- Maintain server-specific artist watchlists.
- Deliver music release notifications.
- Prevent duplicate announcements.
- Process Discord commands.
- Discover and verify artist profiles.
- Manage pending artist searches.
- Synchronize music release catalogs.
- Provide interactive discography browsing.
- Update Discord responses during artist onboarding.
- Improve application reliability and troubleshoot errors.

Application data is not sold or used for advertising.

## 4. Third-Party Services

Metal Release Radar relies on the following services:

- Discord
- Cloudflare Workers and D1
- GitHub Actions
- Apple iTunes Search API
- MusicLink API

These services may process information according to their respective privacy policies.

Artist search terms, artist identifiers, and music release information may be transmitted to external services as necessary to provide application functionality.

## 5. Data Storage and Security

Application data is stored using Cloudflare D1. Authentication credentials are maintained using protected environment secrets.

Temporary Discord interaction tokens used for live artist onboarding are encrypted using AES-256-GCM. The encryption key is maintained separately using protected environment secrets.

These tokens are used to update Discord responses as artist searches and release synchronization progress.

The application also uses Discord request signature verification and permission checks to help prevent unauthorized access.

Reasonable measures are taken to protect application data. However, no online service can guarantee absolute security.

## 6. Data Retention and Deletion

Information may be retained as necessary to provide application functionality, maintain release history, and troubleshoot issues.

Temporary live onboarding records are configured to expire after 14 minutes. Expired records are removed through automated background processing. Records may also be removed earlier when onboarding completes or the associated Discord response becomes unavailable.

Pending artist searches may remain stored until they are completed or dismissed.

Cached music metadata and streaming links may be retained and reused to reduce external API requests.

Removing the application from a Discord server does not automatically delete all associated stored data.

Server administrators may request deletion of their server-specific data by contacting the developer.

Third-party service logs and infrastructure backups may be subject to separate retention policies.

## 7. Changes to This Policy

This Privacy Policy may be updated as application functionality changes.

The latest version will be available through the project's GitHub repository.

## 8. Contact

For privacy questions or data deletion requests, contact the developer through the project's GitHub repository:

https://github.com/simplybass/metal-release-radar

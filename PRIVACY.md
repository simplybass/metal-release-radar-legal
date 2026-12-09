# Privacy Policy — Metal Release Radar

**Effective date: December 6, 2026**

**Last updated: December 8, 2026**

## 1. Introduction

Metal Release Radar is an independently operated Discord application created and maintained by simplybass to provide automated music release notifications, artist tracking, and music discovery.

## 2. Information Collected

Metal Release Radar stores information necessary to provide its functionality, including:

- Discord server and notification channel IDs
- Tracked artists and artist identifiers
- Server configuration and notification preferences
- Music release history
- Notification delivery records and message identifiers
- Cached music metadata and streaming links
- Pending artist search requests
- Artist synchronization status
- Application usage and rate-limit records

The application processes Discord user IDs and permissions to respond to commands and verify authorization.

Temporary interaction records may include user IDs, server IDs, channel IDs, encrypted interaction tokens, artist search information, processing status, and expiration timestamps.

The application does not intentionally collect private messages, passwords, payment information, or personal listening history.

## 3. How Information Is Used

Information is used to:

- Maintain independent server watchlists and settings.
- Deliver automatic and historical release notifications.
- Prevent duplicate announcements.
- Process Discord commands.
- Discover and verify artist profiles.
- Synchronize music release catalogs.
- Provide interactive discography browsing.
- Update artist onboarding responses.
- Enforce usage limits and prevent abuse.
- Maintain backups and support disaster recovery.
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

Production application data is stored using Cloudflare D1. Database backups are maintained in access-restricted storage.

Authentication credentials are maintained using protected secrets.

Temporary Discord interaction tokens used for live artist onboarding are encrypted using AES-256-GCM, with the encryption key maintained separately.

The application uses Discord request signature verification, permission checks, server-specific access controls, and API usage restrictions to help prevent unauthorized access and abuse.

Reasonable measures are taken to protect application data. However, no online service can guarantee absolute security.

## 6. Data Retention and Deletion

Information may be retained as necessary to provide application functionality, maintain release history, and troubleshoot issues.

- Temporary live onboarding records are configured to expire after 14 minutes.
- Temporary bulk removal sessions expire after 15 minutes.
- Pending artist searches may remain stored until completed or dismissed.
- Artist cache records may become eligible for automatic deletion after 30 days without being tracked by any server.
- Shared artist data is protected from automatic deletion while another server continues tracking that artist.
- Shared streaming links and other cached metadata may be retained to reduce external API requests.
- Routine database backups are configured for approximately 30 days of retention.

Automatic cleanup may be delayed by active processing, operational safeguards, or service interruptions.

Removing the application from a Discord server does not automatically delete all associated stored data.

Server administrators may request deletion of their server-specific data by contacting the developer.

Deleted information may remain temporarily in retained backups. Third-party service logs and infrastructure backups may be subject to separate retention policies.

## 7. AI-Assisted Development

Metal Release Radar was developed with assistance from ChatGPT by OpenAI.

Artificial intelligence was used to assist with software development, architecture, troubleshooting, security reviews, and documentation.

The application's normal music tracking and notification functionality does not require a generative AI service.

Discord interactions are not automatically forwarded to ChatGPT for processing as part of normal application operation.

## 8. Changes to This Policy

This Privacy Policy may be updated as application functionality changes.

The latest version will be available through the official public project repository.

## 9. Contact

For privacy questions or data deletion requests, contact the developer through the official project repository:

https://github.com/simplybass/metal-release-radar-legal

Please do not include sensitive personal information or authentication credentials in public GitHub issues.

# Changelog — Metal Release Radar

All notable changes to Metal Release Radar will be documented here.

## v2.9.1 — December 9, 2026

### Community Artist Management
- Added configurable Radar Member permissions.
- Trusted members can add artists without administrator privileges.
- Members can manage their own pending artist searches.
- Artist removal and server management remain administrator-only.

### Improvements
- Faster artist additions through cache-first lookups.
- Improved duplicate artist prevention.
- Reduced unnecessary external searches.
- Optimized bulk artist onboarding.
- Improved help messages and response formatting.

### Security
- Validated role-based authorization.
- Verified pending request ownership and server isolation.
- Verified permission revocation and administrative restrictions.

## v2.9.0 — December 9, 2026

### Discussion Channel Support

- Configure an optional music discussion channel through `/settings`.
- Browse tracked artists, latest releases and discographies in either configured channel.
- Keep automatic release announcements separate from music discussions.
- Preserve administrator-only management controls.
- Maintain independent settings for each Discord server.

## v2.8.3 — December 8, 2026

### Maintenance Update

- Improved database query efficiency.
- Improved automatic cache maintenance.
- Added automatic cleanup of expired usage records.
- Reduced unnecessary application logging.
- Removed obsolete application functionality.
- Improved internal version management.
- Strengthened backup security.
- Verified independent notification delivery across multiple Discord servers.

All existing Discord commands and user-facing features remain available.

## v2.8.2 — December 8, 2026

### Closed Beta

- Simplified historical release backfill with selectable date ranges.
- Optional release type filtering.
- Improved API authentication and input validation.
- Improved notification delivery safeguards.
- Introduced server-specific watchlist and manual scan limits.
- Improved application error logging.
- Updated public documentation and legal policies.

## v2.8.1 — Closed Beta Preparation

- Automatic background notification delivery.
- Preserved notification preferences when changing notification channels.
- Improved backup and disaster recovery procedures.
- Removed temporary command registration functionality.

## v2.8 — Historical Release Backfill

- Introduced `/backfill` for previously unannounced releases.
- Added confirmation previews and duplicate notification protection.
- Added album, EP, and single filtering.
- Reduced manual release scan cooldown to five minutes.

## v2.7 — Interactive Settings

- Introduced interactive server settings.
- Added notification pause and resume controls.
- Improved server configuration management.
- Introduced automatic artist cache retention management.

## v2.6 — Bulk Artist Management

- Introduced bulk artist removal.
- Added interactive artist selection and confirmation.
- Improved artist removal safeguards.

## v2.5 — Artist Management Improvements

- Introduced bulk artist addition.
- Improved artist autocomplete and search accuracy.
- Improved exact artist matching.

## v2.4 — Live Artist Onboarding

- Introduced live artist onboarding status updates.
- Added automatic artist profile discovery.
- Added pending artist search management.
- Improved automatic release synchronization.

---

Metal Release Radar is independently developed and maintained by simplybass with AI-assisted development from ChatGPT by OpenAI.

**Stay loud. Never miss a release. 🤘**

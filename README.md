# InCircle

**Local news and community conversation**

InCircle gives readers a location-aware news feed alongside community posts, short videos and chat in a Flutter app.

## Problem

A regional news story often starts a conversation elsewhere. Readers lose the local context when they switch from a news feed to a separate social or messaging app.

## Implemented features

- **Regional news.** Readers can select a location, browse news by category and open a story in a dedicated reader.
- **Community publishing.** The creator flow supports media selection and post editing. The social feed includes comments and reactions.
- **Chat.** Conversation and inbox screens support direct and group messaging, including media attachments.
- **Moderation and notifications.** Review screens support post approvals and reported content. A scheduled Python workflow prepares notifications and a dispatch component handles delivery.

## Architecture

```mermaid
flowchart LR
  Reader --> App[Flutter app]
  App --> Identity[Firebase Authentication]
  App --> Data[Firestore and Supabase]
  App --> Media[Cloudflare Worker and R2]
  Schedule[Scheduled Python workflow] --> Push[Push delivery]
  Push --> App
```

## Technology stack

| Layer | Technology | Role |
|---|---|---|
| Mobile | Flutter, Dart | News, publishing, chat and media playback |
| Identity and data | Firebase Authentication, Google Sign-In, Cloud Firestore, Supabase/PostgreSQL | Account sessions and application records |
| Media and events | Cloudflare Workers, R2, Firebase Cloud Functions, Firebase Cloud Messaging | Object storage, backend events and push delivery |
| Operations | React, Vite, Python, GitHub Actions | Admin interface and scheduled notification processing |

## Engineering highlights

- Media-heavy feeds use caching and prebuffering to address repeated downloads and playback startup.
- Firebase sign-in, Firestore access rules and Supabase row-level policy definitions provide distinct identity and data-access controls.

## Project status

Nihar Thatikonda self-reports **232 device acquisitions** and **101 monthly active devices** in Google Play for December 2026. These figures have not been independently verified.

A notification-dispatch test, Firebase deployment configuration and a scheduled GitHub Actions workflow are present. Current deployment configuration, test results and delivery rates were not independently verified.

## Resume description

Integrated regional news, multimedia publishing and chat in a Flutter application backed by Firebase, Supabase and Cloudflare media services.

[Architecture](ARCHITECTURE.md) · [Features](FEATURES.md) · [Technology stack](TECH_STACK.md) · [Portfolio](https://nihar-thatikonda.pages.dev)

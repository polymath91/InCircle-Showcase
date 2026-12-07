# InCircle architecture

The mobile client separates screens for news, publishing and chat from services that retrieve records and media. A separate admin interface supports operations. Document-oriented and relational integrations coexist in the inspected client. Production data ownership across the two stores was not independently verified.

```mermaid
flowchart LR
  Reader --> App[Flutter app]
  App --> Identity[Firebase Authentication]
  App --> Data[Firestore and Supabase]
  App --> Media[Cloudflare Worker and R2]
  Schedule[Scheduled Python workflow] --> Push[Push delivery]
  Push --> App
```

## Design considerations

- Media-heavy feeds use caching and prebuffering to address repeated downloads and playback startup.
- Firebase sign-in, Firestore access rules and Supabase row-level policy definitions provide distinct identity and data-access controls.

## Operational evidence

A notification-dispatch test, Firebase deployment configuration and a scheduled GitHub Actions workflow are present. Current deployment configuration, test results and delivery rates were not independently verified.

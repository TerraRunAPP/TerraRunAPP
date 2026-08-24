# Technology platform

English · [Русский](../platform.md)

High-level description for due diligence. **Implementation details, data schemas, and internal APIs are not published.**

---

## Architecture

```mermaid
flowchart TB
    subgraph Client["Mobile client"]
        UI[Flutter · Atlas 2026]
        Native[iOS 15+ · Android 8+]
        Local[Local state + offline-first]
        UI --> Native
        UI --> Local
    end

    subgraph Cloud["Cloud platform"]
        API[REST API · JWT]
        Geo[Geospatial logic]
        Media[Media storage]
        Push[Push notifications]
        Pay[Payments]
        API --> Geo
        API --> Media
        API --> Push
        API --> Pay
    end

    subgraph Web["terrarun.ru"]
        Site[Marketing and support]
    end

    Client -->|HTTPS| API
    Site -.->|pre-registration| Cloud
```

---

## Stack (public summary)

| Layer | Technologies |
|-------|--------------|
| **Client** | Flutter, Atlas 2026, iOS 15+, Android 8+ (API 26+) |
| **Maps & health** | Mapping SDK, Apple Health, Health Connect, BLE heart rate |
| **Payments** | App Store, Google Play, RuStore, web checkout |
| **Server** | Go, PostgreSQL + PostGIS, Redis, object storage |
| **Infrastructure** | Docker, nginx, SSL, CI/CD, monitoring |
| **Integrations** | Email / VK ID / Yandex ID, Strava, APNs, FCM |

---

## Platform domains

Public list of API capabilities (without contracts or endpoints):

- Authentication and profiles
- Territories and route geometry
- Training and trail flags
- Social graph: feed, clubs, events, chats
- World Journey and geo activities
- Subscriptions and payments
- Push notifications
- Coach and organizer dashboards
- AI training plans

**For technical partners:** we provide a brief and API access terms on request — [dev@terrarun.ru](mailto:dev@terrarun.ru).

---

## Principles

- **One client, two platforms.** iOS and Android share one product and one design.
- **Offline-first** on the client — the app works without network; sync runs in the background.
- **Server-side geometry** — territory conflicts are resolved on the platform.
- **Privacy** — personal data is processed per the [privacy policy](https://terrarun.ru/privacy.html).

---

## Intentionally not disclosed

- Source code and development repository structure
- Database schemas and migrations
- Production infrastructure configuration
- Internal admin tools and operational procedures
- Detailed OpenAPI specifications (available to partners under NDA)

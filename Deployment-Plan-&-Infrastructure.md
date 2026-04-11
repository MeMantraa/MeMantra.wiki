# Deployment Plan & Infrastructure

## Release Strategy

A progressive five-stage rollout:

1. **Stakeholder sign-off** at each iteration review
2. **Family & friends testing** via TestFlight, Expo internal builds, and Play Store internal track
3. **Alpha** — invite-only authenticated builds for stakeholder's trusted testers
4. **Beta** — wider distribution with analytics and crash tracking
5. **Full release** — production App Store and Google Play listing

## Deployment Diagram

```mermaid
flowchart LR
    Dev[Developer Laptop] -- push --> GitHub[(GitHub Repo)]
    GitHub -- webhook --> GHA[GitHub Actions CI / Sonar / CodeQL]
    GHA -- on main --> Render[Render Backend Web Service]
    Render <--> Neon[(Neon PostgreSQL)]
    Render <--> RedisSvc[(Redis)]
    Render --> Expo[Expo Push API]
    Expo --> APNs[APNs iOS]
    Expo --> FCM[FCM Android]

    GitHub -- eas build --> EAS[EAS Build]
    EAS --> IOSBuild[iOS IPA]
    EAS --> AndroidBuild[Android AAB]
    IOSBuild --> ASC[App Store Connect]
    AndroidBuild --> Play[Google Play Console]
    ASC --> iPhone[iOS Devices]
    Play --> Android[Android Devices]

    iPhone -- HTTPS --> Render
    Android -- HTTPS --> Render
```

## Infrastructure Components

### Database — Neon PostgreSQL
Managed serverless PostgreSQL with TLS connections, automatic scaling, and a free tier suitable for academic projects. Pre-populated with mantras and categories.

### Backend API — Render
The Express backend deploys to **Render** as a web service.

- **Build**: `pnpm install && pnpm --filter backend build`
- **Start**: `node apps/backend/dist/index.js`
- **Health check**: `/health` endpoint returning status and uptime
- **Environment variables**: `DATABASE_URL`, `JWT_SECRET`, `PORT`, `NODE_ENV`, `ALLOWED_ORIGINS`
- **Auto-deploy** on every push to `main`
- A **Dockerfile** is maintained for containerized deployment as an alternative runtime

### Mobile — EAS Build + App Stores
React Native mobile app built and submitted via **Expo Application Services (EAS)**.

- **Build profiles** (`eas.json`):
  - `development` — internal dev client
  - `preview` — internal distribution IPAs/APKs
  - `production` — store-ready builds with `autoIncrement: true` for iOS build numbers
- **iOS**: `eas build --platform ios` + `eas submit --platform ios` (App Store Connect API key)
- **Android**: `eas build --platform android` + `eas submit --platform android` (Google Play service account)
- **Push notifications**: APNs + FCM via Expo Push service
- **Credentials**: managed by Expo's remote credentials service

### CI/CD — GitHub Actions
Three workflows:
- `ci.yml` — lint, typecheck, test, Turborepo build
- `sonar.yml` — SonarQube analysis
- `codeql.yml` — CodeQL security scanning

Triggers: PRs and pushes to `main`.

## Compliance Pages

The backend serves the public HTML pages required by the App Store and Google Play:
- `/privacy-policy`
- `/terms-of-use`
- `/delete-account`

## Deployment Record

| Date | Environment | Notes |
|------|-------------|-------|
| Release 1 | Internal | First Neon + Render deployment; stakeholder sign-off |
| Release 2 | Family & friends | TestFlight + internal Play Store track; analytics collected |
| Release 3 | Alpha → Beta | iOS App Store review; Apple compliance fixes (purpose strings, blocking, reporting) |
| Release 4 | Full | Production App Store listing; Google Play organization account evaluation |

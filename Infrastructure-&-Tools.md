# Infrastructure & Tools

MeMantra is a TypeScript monorepo using **pnpm workspaces** and **Turborepo**.

## Frontend (Mobile)

| Tool | Version | Purpose |
|------|---------|---------|
| React Native | 0.81 | Cross-platform mobile framework |
| Expo SDK | 54 | Managed workflow, OTA updates, native modules |
| TypeScript | 5.9 | Type safety |
| NativeWind | 4 | Tailwind-style utility classes |
| React Navigation | 7 | Stack and bottom-tab navigation |
| @tanstack/react-query | 5 | Server state, caching, revalidation |
| axios | 1.13 | HTTP client |
| expo-secure-store | 15 | Encrypted local storage (keystore) |
| expo-notifications | 0.32 | Push notifications |
| expo-image-picker / expo-image-manipulator | 17 / 13 | Profile photo capture and editing |
| expo-auth-session | 7 | Google OAuth flow |
| Jest + jest-expo | 29 / 54 | Unit and component testing |

## Backend (API)

| Tool | Version | Purpose |
|------|---------|---------|
| Node.js | 22 LTS | Runtime |
| Express | 5 | HTTP server |
| TypeScript | 5.9 | Type safety |
| Kysely | 0.28 | Type-safe SQL query builder |
| pg | 8.16 | PostgreSQL driver |
| Zod | 4 | Runtime validation |
| BullMQ | 5 | Job queues |
| node-cron | 4 | Cron schedulers |
| bcryptjs | 3 | Password hashing |
| jsonwebtoken | 9 | JWT signing / verification |
| google-auth-library | 10 | Google Sign-In token verification |
| helmet | 8 | Secure HTTP headers |
| cors | 2 | CORS middleware |
| express-rate-limit | 8 | Request throttling |
| Jest + Supertest | 29 / 7 | Unit + integration tests |

## Data & Cache

| Tool | Purpose |
|------|---------|
| PostgreSQL (Neon) | Primary relational database |
| Redis | Cache and BullMQ backing store |

## Notifications

| Tool | Purpose |
|------|---------|
| Redis + BullMQ | Reminder scheduling and job execution |
| Expo Push Notifications | Unified delivery over APNs (iOS) and FCM (Android) |

## Monitoring & Quality

| Tool | Purpose |
|------|---------|
| Custom PerformanceEvent logging | Tracks API latency, DB query duration, screen load (p50, p95, p99) |
| SonarQube / SonarCloud | Code quality and smell detection |
| CodeQL | Static security analysis |
| Dependabot | Automated dependency updates |
| ESLint + Prettier | Linting and formatting |
| Husky + lint-staged | Pre-commit hooks |

## DevOps

| Tool | Purpose |
|------|---------|
| pnpm workspaces | Monorepo dependency management |
| Turborepo | Build orchestration and caching |
| Docker | Backend containerization |
| Render | Backend hosting |
| EAS Build | Mobile builds, iOS/Android submission |
| GitHub Actions | CI/CD (lint, typecheck, test, build, Sonar, CodeQL) |
| GitHub Projects | Issue and milestone tracking |

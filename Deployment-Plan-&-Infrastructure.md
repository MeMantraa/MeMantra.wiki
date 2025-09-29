# Deployment Plan & Infrastructure

## Release Stages
Our planned rollout strategy follows the required stages:

1. **Stakeholder sign-off** → Internal demos at iteration reviews.  
2. **Family & friends test** → Early test builds distributed via Expo + TestFlight / Play Store internal track.  
3. **Alpha (trusted clients)** → Invite-only builds with authentication enabled.  
4. **Beta (wider set)** → Broader distribution with analytics + crash tracking enabled.  
5. **Full release** → Public deployment once the app meets stability, security, and feature completeness requirements.  

---

## Deployment Diagram

```mermaid
flowchart TD
    subgraph MobileApp["Mobile App: React Native + Expo"]
        UI["UI: Tailwind (NativeWind)"]
        State["Redux Toolkit + React Query"]
        Forms["React Hook Form + Zod"]
        Notifications["Expo Notifications + FCM"]
    end

    subgraph Backend["Backend: Node.js 22 + Express"]
        Routes["Zod-validated routes"]
        Auth["Clerk / Auth0"]
        API["REST API"]
        Jobs["BullMQ workers"]
    end

    subgraph Infra["Infrastructure"]
        DB["PostgreSQL (Neon / Supabase)"]
        Cache["Redis (Upstash)"]
        Storage["S3 (Cloudflare R2)"]
    end

    subgraph DevOps["DevEx, CI/CD & Security"]
        CI["GitHub Actions"]
        Build["EAS Build & OTA Updates"]
        Docker["Docker (API + worker)"]
        Hosting["Fly.io / Railway"]
        Analytics["Firebase Analytics + Sentry"]
    end

    MobileApp --> Backend
    Backend --> DB
    Backend --> Cache
    Backend --> Storage
    CI --> Build
    CI --> Docker
    Docker --> Hosting
    Hosting --> Backend

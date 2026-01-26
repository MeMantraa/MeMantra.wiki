# Deployment Plan & Infrastructure

## Release Stages
Our planned rollout strategy follows the required stages:

1. **Stakeholder sign-off** → Internal demos at iteration reviews.  
2. **Family & friends test** → Early test builds distributed via Expo + TestFlight / Play Store internal track.  
3. **Alpha (trusted clients)** → Invite-only builds with authentication enabled.  
4. **Beta (wider set)** → Broader distribution with analytics + crash tracking enabled.  
5. **Full release** → Public deployment once the app meets stability, security, and feature completeness requirements.  

---
## Infrastructure Deployment

We will be deploying our technologies to hosted environments throughout the project’s development cycle.  
While full deployment will be achieved later, some components, such as the database, are prioritized early to ensure a consistent and collaborative development process.  
Certain deployments, like the **Database Deployment**, have been initialized from the start to support core backend functionalities, while others will be planned and deployed progressively as the project evolves or closer to the production release for stakeholders.  
Further deployment strategies and release plans will be refined as the project moves into later iterations.
## Database Deployment: On Neon

The database is a critical component of the Me Mantra backend, responsible for storing and synchronizing all mantra, user, and collection data across the system.  
To ensure consistency and shared access among all developers, we migrated from a local PostgreSQL setup to a **hosted PostgreSQL instance on [Neon](https://neon.tech/)**.

This migration allows all team members to work with a **centralized, synced, and always-available database**, ensuring that everyone develops and tests against the same dataset.  
Neon offers key advantages that made it an ideal choice for our current development phase:

- **Free tier with no time limit**, suitable for academic and prototype-level projects.  
- **Cloud-hosted PostgreSQL** with full SQL functionality and versioning.  
- **Automatic scaling and continuous availability** without requiring local setup.  
- **Shared connection URL**, allowing all team members to access the same environment securely.

By deploying on Neon, we streamlined backend integration and avoided inconsistencies caused by local database differences. More importantly, the team retains **full administrative control** over the PostgreSQL database hosted on Neon. All schema updates, data migrations, and management operations are handled directly by the team, ensuring flexibility and control while benefiting from Neon’s infrastructure.
  
The database has been **initialized and pre-populated with some data**, ensuring smooth onboarding and immediate functionality for the backend and frontend teams.

This shared setup also makes it easy to extend or migrate to production infrastructure in the future.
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

```

---
## User Acquisition Strategy

### A. Team and Stakeholder testing
This release includes the deployment on google app store in order for team members to test out the application. This also includes stakeholder testing and feedback which is essential for understanding the current functionality of the application.

### B. Small release to Public
This will consist of a small population of 5 to 20 people to test the functionality of the application. This will reveal the weak points that must be fixed in order to ensure usability of the application.

### C. Soft Launch + Controlled Exposure 
The application will be lightly advertised on channels such as reddit and also talked about at University. The stakeholder also owns a fitness company which we will attempt to gain users from. This is a good strategy because the application will attract people who are well-being focused which is similar to what the stakeholders current company does. 

### D. Free Trials and Sharing
We will offer 1 week free trials to individuals and we will also include opportunities throughout the application to send Mantras to friends. This link will lead individuals to download the application.
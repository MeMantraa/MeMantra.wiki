# Infrastructure & Tools

| Area           | Choice                                            | Notes                                                                 |
|----------------|---------------------------------------------------|-----------------------------------------------------------------------|
| Frontend       | React Native + Expo (TypeScript), NativeWind (Tailwind)     | Cross-platform mobile app, utility-first styling.                     |
| State Management    | React Query + Zustand                        | Manages separating server and client state.                    |
| Forms          | React Hook Form + Zod                             | Handles user input, form submission, and schema validation.                                  |
| Backend        | Node.js (LTS 22) + Express (TypeScript)           | Backend REST API framework.                                           |
| Validation     | Zod                                               | Input validation for API requests.                                    |
| Auth           | JWT + OAuth Library                                | Local auth + OAuth (Google/Apple).                                    |
| Database       | PostgreSQL                                        | Relational DB for users, mantras, tags, ratings, collections.         |
| ORM            | Kysely                                 | Lightweight and sql-based with type safety .                     |
| Caching/Jobs(*)   | Redis + BullMQ                                    | Queue management, caching, and scheduling notifications.              |
| Storage(*)       | MinIO                                             | S3-compatible object storage for user-uploaded images.                |
| Notifications  | APNs (Apple) & FCM (Google), Redis + BullMQ       | External push delivery (unavoidable); Redis handles scheduling logic. |
| Analytics      | PostHog, Postgres event logging , Sentry                  | Engagement tracking + custom event logging table + error tracking.                     |
| Quality        | SonarQube, ESLint, Prettier, Jest Coverage        | Code quality, linting, formatting, and test coverage.                 |
| Security       | Helmet, CORS, express-rate-limit, Zod             | Security headers, rate limiting, input validation, OWASP checklist.   |
| Monitoring(*)     | Prometheus + Grafana                              | Metrics collection and dashboards for API performance and DB health.  |
| CI/CD          | GitHub Actions                                    | Automated pipelines: lint → test → build → deploy.                    |
| Infrastructure | Docker + Docker Compose, pgAdmin, GitHub Projects | Containerization, DB admin, and iteration planning.                   |

(*) To be determined if needed

## Frontend (Mobile App)
- **React Native + Expo (TypeScript)** – Cross-platform mobile framework.  
- **NativeWind (Tailwind)** – Utility-first styling.  
- **React Query + Zustand** – Manages server-state synchronization and global session state.  
- **React Hook Form + Zod** – Form handling and schema validation.  
- **Testing:** Jest, React Native Testing Library, Maestro (end-to-end device tests).  

## Backend (API & Services)
- **Node.js + Express (TypeScript)** – REST API framework.  
- **Zod** – Request validation and runtime type checking.  
- **JWT + OAuth Libraries** – Local authentication plus OAuth flows (Google/Apple).  
- **Testing:** Jest (unit), Supertest (integration), nock (mocking).  

## Database & Caching
- **PostgreSQL** – Relational database for users, mantras, tags, ratings, and collections.  
- **Redis + BullMQ** – Handles caching, job queues, and scheduling of notifications.  
- **Kysely ORM** – Type-safe DB queries and migrations.  

## Storage
- **MinIO** – Self-hosted, S3-compatible object storage for images/pictures.  
- **Amazon S3 (optional)** - External cloud service 

## Notifications
- **Redis + BullMQ** – Scheduling logic for reminders and daily/weekly notifications.  
- **APNs (Apple) & FCM (Google)** – External push notification delivery (unavoidable).  

## Analytics
- **PostHog** – Open-source product analytics tool for engagement tracking, funnels, and retention.  
- **Postgres event logging (user_events table)** – Custom lightweight tracking of user actions.  
- **Jest Coverage Reports** – Ensures test quality and code coverage metrics.
- **Sentry** - Error tracking.  

## Quality & Security
- **SonarQube** – Code quality and maintainability checks.  
- **ESLint + Prettier + TypeScript strict** – Linting, formatting, and strict typing.  
- **Helmet, CORS, express-rate-limit** – Backend security hardening.  
- **Zod (API validation) + OWASP ASVS (Application Security Verification Standard) checklist** – Input validation and documented security practices.  

## Monitoring
- **Prometheus + Grafana** – Prometheus collects performance and usage metrics (API latency, error rates, DB health, Redis stats). Grafana provides real-time dashboards and alerts. Gives visibility into how the system performs under load and helps identify bottlenecks.  

## DevOps & Infrastructure
- **Docker + Docker Compose** – Containerization for backend, Postgres, Redis, MinIO, SonarQube, Prometheus, Grafana.  
- **GitHub Actions** – CI/CD pipelines.  
- **pgAdmin** – Database administration tool.  
- **GitHub Projects** – Iteration planning, issue tracking, and milestones.  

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
- **PostgreSQL (on Neon)** – Cloud-hosted relational database storing users, mantras, categories, likes, collections, and reminders.  
  Deployed on Neon for shared team access, real-time synchronization, and centralized management.    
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
<img width="774" height="334" alt="image" src="https://github.com/user-attachments/assets/8380858f-8c21-418d-9a89-c172d174fb00" />
<img width="983" height="419" alt="image" src="https://github.com/user-attachments/assets/89c874a6-430b-40a7-88e9-b00a4a2dc93f" />
<img width="684" height="376" alt="image" src="https://github.com/user-attachments/assets/89dd899e-1e1e-4159-89be-4a5ad4a5e6a2" />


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

---

## Database Technology Choice

### Online Hosting
To simplify development and ensure consistent access, our database is hosted online using **Neon**, a cloud-based PostgreSQL service.  
This setup allows the team to collaborate in real time, ensuring all members work on the same dataset without the complexity of local setup or inconsistent data states. The database remains fully managed by the team, ensuring full control over schema design, migrations, and data integrity.

**Advantages of Online Hosting:**
- **Easy Access:** Team members can connect securely to the same PostgreSQL instance from anywhere without port forwarding or local configuration.  
- **Real-time Collaboration:** Everyone shares a single live dataset, avoiding schema mismatches or versioning conflicts between developers.  
- **Simplified Setup:** Developers can connect using database credentials alone, eliminating the need for complex configurations. 

### Relational Database Choice
Our decision to use a **relational database (PostgreSQL)** is based on the nature of the Me Mantra system, which requires complex data relationships and transactional consistency.

**Key Factors:**
- **Complex Data Relationships:** The system relies on multiple relationships (Users ↔ Collections ↔ Mantras ↔ Categories) that require robust join operations.  
- **ACID Compliance:** PostgreSQL ensures Atomicity, Consistency, Isolation, and Durability essential for maintaining reliable user and mantra interactions.  
- **Scalability:** The database can easily scale to handle thousands of records and transactions without performance issues.  
- **Team Familiarity:** The development team is proficient with PostgreSQL and its integration with TypeScript via Kysely ORM.

##### Why PostgreSQL
- **Open Source & Reliable:** PostgreSQL is fully open-source, with no licensing costs and strong community support.  
- **Feature-Rich:** Advanced support for JSON data, full-text search, indexing, and complex queries.  
- **Type Safety:** Integrates seamlessly with Kysely ORM for strongly typed queries in TypeScript, minimizing runtime errors.  
- **Better Fit for Our Use Case:** PostgreSQL’s flexibility with relational joins, JSON storage, and strict consistency fits Me Mantra’s modular and data-driven design.

---

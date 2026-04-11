# Overall Architecture & Class Diagrams                                                                                                                
                                                                                                                                                         
  ## High-Level Architecture                                                                                                                             
                                                                                                                                                       
  MeMantra follows a layered **MVC (Model-View-Controller)** architecture. The React Native mobile app communicates with an Express REST API, which      
  persists data in PostgreSQL (Neon) and uses Redis + BullMQ for background jobs and scheduled push notifications.

  ```mermaid
  flowchart TB
      subgraph Client["Mobile Client (React Native + Expo)"]
          UI[Screens and Components]
          State[React Query Cache]
          SecureStore[expo-secure-store]
          UI --> State
          UI --> SecureStore
      end

      subgraph Backend["Backend (Node.js + Express)"]
          Routes[Routes]
          Controllers[Controllers]
          Services[Services]
          Models[Models / Kysely]
          Middleware[Auth / Zod / Helmet / CORS]
          Workers[BullMQ Workers]
          Schedulers[Cron Schedulers]
          Routes --> Middleware --> Controllers --> Services --> Models
          Schedulers --> Workers --> Services
      end

      subgraph Data["Data Layer"]
          PG[(PostgreSQL - Neon)]
          Redis[(Redis - BullMQ)]
      end

      subgraph External["External Services"]
          Expo[Expo Push / APNs / FCM]
          Google[Google OAuth]
      end

      Client -- HTTPS / REST --> Backend
      Models --> PG
      Workers --> Redis
      Backend --> Expo
      Backend --> Google

  Layered Design

  ┌──────────────────────────────────────────────────┬────────────────────────────────────────────────────────────────────┐
  │                      Layer                       │                           Responsibility                           │
  ├──────────────────────────────────────────────────┼────────────────────────────────────────────────────────────────────┤
  │ Presentation (Mobile screens, React Query hooks) │ User interaction, local state, optimistic updates                  │
  ├──────────────────────────────────────────────────┼────────────────────────────────────────────────────────────────────┤
  │ API Layer (Express routes + middleware)          │ Request parsing, auth, rate-limiting, validation                   │
  ├──────────────────────────────────────────────────┼────────────────────────────────────────────────────────────────────┤
  │ Controller Layer                                 │ Translates HTTP into service calls, formats responses              │
  ├──────────────────────────────────────────────────┼────────────────────────────────────────────────────────────────────┤
  │ Service Layer                                    │ Domain rules, orchestration, transactions                          │
  ├──────────────────────────────────────────────────┼────────────────────────────────────────────────────────────────────┤
  │ Model / Data Layer (Kysely)                      │ Type-safe SQL queries against PostgreSQL                           │
  ├──────────────────────────────────────────────────┼────────────────────────────────────────────────────────────────────┤
  │ Background Layer (BullMQ workers + cron)         │ Scheduled notifications, recommendation jobs, engagement analytics │
  └──────────────────────────────────────────────────┴────────────────────────────────────────────────────────────────────┘

  Domain Class Diagram

  The PostgreSQL schema holds 22 tables grouped into five domains. Simplified entity relationships:

  classDiagram
      class User {
          user_id PK
          username
          email
          password_hash
          auth_provider
          profile_photo
          timezone
      }
      class Mantra {
          mantra_id PK
          title
          key_takeaway
          negative_thoughts
          cbt_principles
      }
      class Category {
          category_id PK
          name
          parent_id
      }
      class Collection {
          collection_id PK
          user_id FK
          name
      }
      class JournalEntry {
          journal_id PK
          user_id FK
          mantra_id FK
          content
          mood
      }
      class Rating {
          rating_id PK
          user_id FK
          mantra_id FK
          rating
      }
      class Like {
          like_id PK
          user_id FK
          mantra_id FK
      }
      class Conversation {
          conversation_id PK
          user1_id FK
          user2_id FK
      }
      class Message {
          message_id PK
          conversation_id FK
          sender_id FK
          content
      }
      class MessageReport {
          report_id PK
          message_id FK
          reported_by_id FK
          reason
          status
      }
      class UserBlock {
          block_id PK
          blocker_id FK
          blocked_id FK
      }
      class Reminder {
          reminder_id PK
          user_id FK
          mantra_id FK
          schedule_times
          schedule_days
      }

      User "1" -- "many" Collection
      User "1" -- "many" JournalEntry
      User "1" -- "many" Rating
      User "1" -- "many" Like
      User "1" -- "many" Reminder
      User "1" -- "many" Message : sends
      User "1" -- "many" MessageReport : reports
      User "1" -- "many" UserBlock : blocks
      Mantra "many" -- "many" Category
      Mantra "1" -- "many" JournalEntry
      Mantra "1" -- "many" Rating
      Mantra "1" -- "many" Like
      Collection "many" -- "many" Mantra
      Conversation "1" -- "many" Message
      Message "1" -- "many" MessageReport

  Full Database Schema (22 tables)

  Users & Auth

  ┌────────────────────────┬──────────────────────────────────────┐
  │         Table          │               Purpose                │
  ├────────────────────────┼──────────────────────────────────────┤
  │ User                   │ Core profile + authentication        │
  ├────────────────────────┼──────────────────────────────────────┤
  │ Admin                  │ Elevated roles for mantra management │
  ├────────────────────────┼──────────────────────────────────────┤
  │ PasswordResetToken     │ One-time password reset codes        │
  ├────────────────────────┼──────────────────────────────────────┤
  │ EmailVerificationToken │ Email verification codes             │
  └────────────────────────┴──────────────────────────────────────┘

  Mantras & Content

  ┌──────────────────┬────────────────────────────────┐
  │      Table       │            Purpose             │
  ├──────────────────┼────────────────────────────────┤
  │ Mantra           │ Core content with CBT metadata │
  ├──────────────────┼────────────────────────────────┤
  │ Category         │ Mantra grouping and filtering  │
  ├──────────────────┼────────────────────────────────┤
  │ MantraCategory   │ Many-to-many junction          │
  ├──────────────────┼────────────────────────────────┤
  │ Like             │ User likes on mantras          │
  ├──────────────────┼────────────────────────────────┤
  │ Rating           │ User ratings and reviews       │
  ├──────────────────┼────────────────────────────────┤
  │ Collection       │ User-created folders           │
  ├──────────────────┼────────────────────────────────┤
  │ CollectionMantra │ Collections ↔ mantras junction │
  └──────────────────┴────────────────────────────────┘

  Journaling & Engagement

  ┌───────────────────┬───────────────────────────────────────────┐
  │       Table       │                  Purpose                  │
  ├───────────────────┼───────────────────────────────────────────┤
  │ JournalEntry      │ Private journal entries linked to mantras │
  ├───────────────────┼───────────────────────────────────────────┤
  │ Reminder          │ Scheduled mantra/journal notifications    │
  ├───────────────────┼───────────────────────────────────────────┤
  │ RecommendationLog │ Algorithmic recommendation history        │
  ├───────────────────┼───────────────────────────────────────────┤
  │ UserCategoryScore │ Per-user category affinity scores         │
  ├───────────────────┼───────────────────────────────────────────┤
  │ EngagementEvent   │ Event stream for engagement analysis      │
  └───────────────────┴───────────────────────────────────────────┘

  Messaging & Safety

  ┌─────────────────┬─────────────────────────────┐
  │      Table      │           Purpose           │
  ├─────────────────┼─────────────────────────────┤
  │ Conversation    │ 1-on-1 user conversations   │
  ├─────────────────┼─────────────────────────────┤
  │ Message         │ Individual chat messages    │
  ├─────────────────┼─────────────────────────────┤
  │ MessageReaction │ Emoji reactions on messages │
  ├─────────────────┼─────────────────────────────┤
  │ MessageReport   │ User reports on messages    │
  ├─────────────────┼─────────────────────────────┤
  │ UserBlock       │ User-to-user blocking       │
  └─────────────────┴─────────────────────────────┘

  Performance Monitoring

  ┌──────────────────┬─────────────────────────────────────┐
  │      Table       │               Purpose               │
  ├──────────────────┼─────────────────────────────────────┤
  │ PerformanceEvent │ Custom API / query / screen metrics │
  └──────────────────┴─────────────────────────────────────┘

  CBT Integration

  Each mantra includes structured Cognitive Behavioral Therapy components:
  - Title and key takeaway
  - Negative thoughts being reframed
  - CBT principle applied
  - Background description and author insight
  - Academic references

  Architectural Principles

  - Service Layer Pattern — keeps domain logic out of controllers
  - Stateless JWT Auth — mobile-first, no server-side sessions
  - End-to-end Type Safety — Zod at the edges, Kysely in the data layer
  - Background Jobs — BullMQ decouples long-running work from HTTP

  ---
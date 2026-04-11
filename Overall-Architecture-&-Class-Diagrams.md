 # Overall Architecture & Class Diagrams

  ## System Architecture Overview

  MeMantra follows an **MVC (Model-View-Controller) architecture** with a React Native (Expo) mobile frontend communicating with a Node.js + Express backend via a
  REST API. The backend uses PostgreSQL (hosted on Neon) accessed through the Kysely type-safe query builder, with Redis + BullMQ handling background jobs,
  scheduled notifications, and caching.

  **Data Flow:**
  1. Users interact with the React Native (Expo) app
  2. The app sends authenticated REST calls to the Express backend
  3. Controllers delegate to services that enforce domain rules
  4. Services use Kysely to query PostgreSQL
  5. BullMQ workers process reminders, recommendations, and engagement optimization in the background
  6. Push notifications are delivered via APNs (iOS) and FCM (Android)

  ## Core Technology Stack

  - **Frontend:** React Native 0.81 + Expo SDK 54 (TypeScript), NativeWind, React Query, React Navigation
  - **Backend:** Node.js 22 + Express 5 (TypeScript)
  - **Database:** PostgreSQL (Neon) via Kysely
  - **Queue / Cache:** Redis + BullMQ
  - **Authentication:** JWT + Google OAuth

  ## Architectural Design Principles

  - **Service Layer Pattern:** Controllers handle request validation, auth, and response formatting; services contain domain logic and database operations.
  - **Stateless JWT Authentication:** Supports a mobile-first architecture without server-side sessions.
  - **Type Safety End-to-End:** Zod validates request bodies; Kysely provides compile-time type-safe queries.
  - **Background Jobs:** BullMQ workers decouple long-running tasks (notifications, recommendations) from HTTP requests.

  ## Database Schema

  The PostgreSQL schema contains **22 tables** grouped by domain:

  ### Users & Auth
  | Table | Purpose |
  |-------|---------|
  | User | Core profile + authentication |
  | Admin | Elevated roles for mantra management |
  | PasswordResetToken | One-time password reset codes |
  | EmailVerificationToken | Email verification codes |

  ### Mantras & Content
  | Table | Purpose |
  |-------|---------|
  | Mantra | Core content with CBT metadata |
  | Category | Mantra grouping and filtering |
  | MantraCategory | Many-to-many junction |
  | Like | User likes on mantras |
  | Rating | User ratings and reviews |
  | Collection | User-created folders |
  | CollectionMantra | Collections ↔ mantras junction |

  ### Journaling & Engagement
  | Table | Purpose |
  |-------|---------|
  | JournalEntry | Private journal entries linked to mantras |
  | Reminder | Scheduled mantra/journal notifications |
  | RecommendationLog | Algorithmic recommendation history |
  | UserCategoryScore | Per-user category affinity scores |
  | EngagementEvent | Event stream for engagement analysis |

  ### Messaging & Safety
  | Table | Purpose |
  |-------|---------|
  | Conversation | 1-on-1 user conversations |
  | Message | Individual chat messages |
  | MessageReaction | Emoji reactions on messages |
  | MessageReport | User reports on messages |
  | UserBlock | User-to-user blocking |

  ### Performance Monitoring
  | Table | Purpose |
  |-------|---------|
  | PerformanceEvent | Custom API / query / screen metrics |

  ## CBT Integration

  Each mantra includes structured Cognitive Behavioral Therapy components:
  - Title and key takeaway
  - Negative thoughts being reframed
  - CBT principle applied
  - Background description and author insight
  - Academic references

  ## Key Features

  - Personalized mantra recommendations with per-category affinity scoring
  - Mantra library with categories, likes, ratings, and collections
  - Private journaling linked to mantras
  - User-to-user direct messaging with reactions, reporting, and blocking
  - Scheduled push notifications with optimal-time send algorithm
  - Custom performance monitoring (API latency, query timing, screen load)
  - Google Sign-In + email/password authentication
# Overall Architecture & Class Diagrams

## 1. High-Level System Architecture diagram [Issue #21](https://github.com/YFrancis10/MeMantra/issues/21)
<img width="492" height="760" alt="image" src="https://github.com/user-attachments/assets/383878b3-a2c9-409c-b76b-51abf3089158" />

#### Data Flow
1. Users interact with the React Native app
2. The app communicates with the Node.js backend through REST API calls
3. The backend processes requests, interacts with the PostgreSQL database via Kysely ORM
4. The backend returns responses to the client app
5. Push notifications are sent to users based on their preferences

#### Key Features Implementation
- **Mantra Library**: Stored in PostgreSQL with categories and tags
- **User Accounts**: Authentication and profile management
- **Bookmarking**: User-specific records stored in the database
- **Notifications**: Scheduled through backend services
- **Recommendation Algorithm**: Implemented as a service in the backend

## 2. Class Diagram [Issue #20](https://github.com/YFrancis10/MeMantra/issues/20)
link: https://drive.google.com/file/d/1XJfxJ_K3LmPttFLHFSPUb7TDt1W84-1x/view?usp=sharing
<img width="1087" height="777" alt="image" src="https://github.com/user-attachments/assets/ec65dbed-11f2-43a7-94b3-7774e2daa514" />

## 3. Database Schema

<p align="center">
  <img 
    src="https://github.com/user-attachments/assets/4f19dc04-e23f-4445-a81e-5f3ae90f801f" style="width:100%; max-width:1100px; height:auto; border-radius:10px;"
  />
</p>

## 4. Sequence Diagrams
#### HomeScreen opening and loading mantras
![Sequence1](https://github.com/user-attachments/assets/3a499a3e-9326-4c9e-81f0-bc0ec0738757)

#### Admin creates Mantra
![Sequence2](https://github.com/user-attachments/assets/e16acf34-3137-445d-bdd5-95614cc000c5)

#### Admin deletes Mantra
![Sequence3](https://github.com/user-attachments/assets/0a58dadd-89c1-420e-a516-5f29aa5edd8f)

## 5. Architectural Design Decisions

#### Service Layer Between Controllers and Database
MeMantra uses a dedicated service layer between API controllers and the database to separate HTTP concerns from business logic. Controllers handle request validation, authentication, and response formatting, while services encapsulate domain rules and coordinate database operations.

This separation improves maintainability, testability, and reusability, and allows database access to evolve independently of routing logic.

#### JWT Authentication Justification
The system uses JWT-based authentication to support a stateless, mobile-first architecture. JWTs allow the backend to remain scalable without server-side session storage and integrate naturally with the React Native client. Authorization data is embedded in token claims and enforced via middleware, enabling consistent access control across all protected endpoints.

### The Me Mantra database follows a relational design: 

| **Table** | **Purpose** | **Key Relationships / Notes** |
|------------|-------------|-------------------------------|
| **User** | Stores all registered users and their authentication details. | Linked with Admin, Like, Collection, Reminder, and RecommendationLog tables. |
| **Admin** | Represents admin users with elevated privileges to create and manage mantras. | References User table through `admin_id`. |
| **Mantra** | Core content of the application includes title, CBT principles, background, Jamie’s take, and references. | Linked to multiple tables: MantraCategory, Like, CollectionMantra, Reminder, and RecommendationLog. |
| **Category** | Defines how mantras are grouped and filtered (e.g., by emotion, CBT principle, context, or reference). | Connected to Mantra through the MantraCategory table. |
| **MantraCategory** | Junction table connecting Mantras and Categories (many-to-many). | Allows each mantra to belong to multiple categories for flexible filtering. |
| **Like** | Tracks which users liked which mantras. | Links User and Mantra tables; supports engagement analytics. |
| **Collection** | Represents a user-created folder or playlist of saved mantras. | Linked to User and Mantra via the CollectionMantra junction table. |
| **CollectionMantra** | Junction table linking Collections and Mantras, tracking when and by whom each mantra was added. | Enables personalized and collaborative collections. |
| **Reminder** | Manages user-set reminders for specific mantras with scheduling and status options. | Links User and Mantra tables; supports daily or recurring reminders. |
| **RecommendationLog** | Stores automatically generated mantra recommendations and their reasoning. | Connects User and Mantra tables; supports future Algorithm-based personalization. |

## 6. CBT Integration Details

**How CBT Differentiates MeMantra**

Unlike simple affirmation apps, every mantra in MeMantra includes structured CBT components:

| Component | Purpose |
|-----------|---------|
| **The Mantra** | Core affirmation statement |
| **Negative Thought Replaced** | Identifies the cognitive distortion being challenged |
| **CBT Principle** | Names the therapeutic technique (cognitive restructuring, thought challenging, etc.) |
| **Background** | Context and research supporting effectiveness |
| **Jamie's Take** | Founder's personal insight and practical application |
| **References** | Academic or clinical sources |

**Therapeutic Integration**

MeMantra is designed to complement professional therapy, not replace it:
- Users in therapy can use mantras as between-session reinforcement
- Content aligns with established CBT practices taught by therapists
- Clear disclaimers direct users to professional help when needed
- Crisis resources (hotlines, mental health links) are accessible in-app


Each table collectively supports key Me Mantra features such as user personalization, mantra categorization, reminders, and recommendations while maintaining modular and scalable relationships.
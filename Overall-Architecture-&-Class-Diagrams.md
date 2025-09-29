# Overall Architecture & Class Diagrams

## High-Level System Architecture diagram [Issue #21](https://github.com/YFrancis10/MeMantra/issues/21)
<img width="601" height="981" alt="MeMantraArchitecture drawio" src="https://github.com/user-attachments/assets/36a39cf9-863b-4b05-9a94-e08c6f4e2e9b" />

#### Data Flow
1. Users interact with the React Native app
2. The app communicates with the Node.js backend through REST API calls
3. The backend processes requests, interacts with the PostgreSQL database via ORM
4. The backend returns responses to the client app
5. Push notifications are sent to users based on their preferences

#### Key Features Implementation
- **Mantra Library**: Stored in PostgreSQL with categories and tags
- **User Accounts**: Authentication and profile management
- **Bookmarking**: User-specific records stored in the database
- **Notifications**: Scheduled through backend services
- **Recommendation Algorithm**: Implemented as a service in the backend

## Class Diagram [Issue #20](https://github.com/YFrancis10/MeMantra/issues/20)
<img width="992" height="828" alt="image" src="https://github.com/user-attachments/assets/e80b71ab-e510-4323-823b-91a813948a2b" />

## Change Log
- Only document what changed from previous iteration.

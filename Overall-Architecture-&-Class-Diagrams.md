# Overall Architecture & Class Diagrams

## 1. High-Level System Architecture diagram [Issue #21](https://github.com/YFrancis10/MeMantra/issues/21)
<img width="602" height="982" alt="image" src="https://github.com/user-attachments/assets/dc750d50-b81e-4ef9-ac01-fdcf23211874" />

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
<img width="977" height="825" alt="image" src="https://github.com/user-attachments/assets/e1038ac8-0e12-4c7d-8153-b5a964e9efac" />

## 3. Database Schema

<p align="center">
  <img 
    src="https://github.com/user-attachments/assets/4f19dc04-e23f-4445-a81e-5f3ae90f801f" style="width:100%; max-width:1100px; height:auto; border-radius:10px;"
  />
</p>


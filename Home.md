# Habit Tracker Application - Architecture and Requirements

## 1. Basic Architecture

### Front-end Architecture

- **Framework**: React with Vite
- **UI Library**: Bootstrap and react-bootstrap
  - Advantages: Responsive design, extensive component library, customizable
- **Routing**: react-router-dom
  - Advantages: Declarative routing, easy nested routing
- **State Management**: Redux
  - Advantages: Centralized state management, predictable state updates
- **Authentication**: Clerk
  - Advantages: Easy integration, supports multiple auth methods including Google
- **Deployment**: Vercel
  - Advantages: Easy deployment, automatic CI/CD, good performance

### Back-end Architecture

- **Framework**: Spring Boot (Java)
  - Advantages: Robust, scalable, extensive ecosystem
- **Database**: PostgreSQL
  - Advantages: Relational structure suits the data model, good performance, open-source
- **API Security**: JWT (JSON Web Tokens)
  - Advantages: Stateless authentication, scalable

### System Architecture Diagram

```mermaid
graph TD
    A[User] -->|Interacts with| B[Front-end React App]
    B -->|API Requests| C[Spring Boot Backend]
    C -->|Queries| D[PostgreSQL Database]
    C -->|Sends| E[Email Notifications]
    C -->|Pushes| F[Browser Notifications]
    B -->|Authenticates| G[Clerk Auth Service]
```

## 2. Product Requirements

### Functional Requirements

1. User Authentication
   - Sign up using email or Google account
   - Sign in to access protected sections
   - Sign out functionality

2. Habit Management
   - Create new habits with name, frequency, and reminders
   - Edit existing habits
   - Delete habits
   - Mark habits as completed
   - Sort and hide completed habits

3. Routine Scheduling
   - Set recurring routines (daily, weekly, specific days)
   - Involve other users in routines

4. Notification System
   - Send periodic notifications based on defined routines
   - Browser notifications for activity tracking
   - Email notifications for involved users

5. Progress Tracking
   - Track completion of individual activities
   - Display progress graphs (daily, weekly, monthly)

6. Reporting
   - Generate reports on habit follow-up (daily, weekly, monthly)

7. User Interface
   - Implement dark mode
   - Support multiple languages

### Non-Functional Requirements

1. Performance
   - Page load time < 2 seconds
   - API response time < 200ms for 95% of requests

2. Scalability
   - Support up to 100,000 concurrent users
   - Horizontal scaling capability for both front-end and back-end

3. Security
   - Implement HTTPS for all communications
   - Use JWT for secure API authentication
   - Encrypt sensitive user data in the database
   - Implement rate limiting to prevent abuse

4. Maintainability
   - Follow clean code principles and best practices
   - Implement comprehensive unit and integration tests
   - Use Git for version control with a clear branching strategy
   - Document API endpoints and major components

## 3. Data Requirements

### Data Creation

1. Users Table
   - Fields: id, username, email, hashed_password, created_at, updated_at

2. Habits Table
   - Fields: id, user_id (FK), name, frequency, reminder_time, created_at, updated_at

3. Habit Logs Table
   - Fields: id, habit_id (FK), completed_at

4. Notifications Table
   - Fields: id, user_id (FK), habit_id (FK), message, scheduled_at, sent_at

### Data Edition

1. Users
   - Allow updates to username, email, and password
   - Track last update time

2. Habits
   - Allow updates to name, frequency, and reminder time
   - Track last update time

3. Habit Logs
   - Allow updating completion status and time

4. Notifications
   - Allow updating scheduled time and message

### Data Deletion

1. Users
   - Implement soft delete to maintain referential integrity
   - Hard delete option with cascading delete of associated data

2. Habits
   - Allow individual habit deletion
   - Cascade delete associated habit logs and notifications

3. Habit Logs
   - Allow deletion of individual log entries

4. Notifications
   - Allow deletion of sent notifications after a certain period

### Data Model Diagram

```mermaid
erDiagram
    USERS ||--o{ HABITS : creates
    USERS ||--o{ NOTIFICATIONS : receives
    HABITS ||--o{ HABIT_LOGS : tracks
    HABITS ||--o{ NOTIFICATIONS : generates

    USERS {
        int id PK
        string username
        string email
        string hashed_password
        datetime created_at
        datetime updated_at
    }

    HABITS {
        int id PK
        int user_id FK
        string name
        string frequency
        time reminder_time
        datetime created_at
        datetime updated_at
    }

    HABIT_LOGS {
        int id PK
        int habit_id FK
        datetime completed_at
    }

    NOTIFICATIONS {
        int id PK
        int user_id FK
        int habit_id FK
        string message
        datetime scheduled_at
        datetime sent_at
    }
```

This comprehensive breakdown covers the basic architecture, product requirements, and data requirements for your habit tracking application. The architecture leverages the technologies you've specified, and the requirements are tailored to meet the project's needs while considering performance, scalability, security, and maintainability.
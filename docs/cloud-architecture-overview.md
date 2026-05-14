# Cloud Architecture Overview

This monorepo contains a React frontend and an Express backend API. The frontend sends HTTP requests to the API for task operations, and the API stores task data in an in-memory SQLite database for the lifetime of the running backend process.

## System Context

```mermaid
flowchart LR
    user[User]
    frontend[React Frontend\npackages/frontend]
    api[Express API\npackages/backend]
    store[(In-Memory SQLite Store)]

    user --> frontend
    frontend -->|HTTP /api/tasks| api
    api --> store
```

## Create TODO Sequence

```mermaid
sequenceDiagram
    actor User
    participant Frontend as React Frontend
    participant API as Express API
    participant Store as In-Memory SQLite Store

    User->>Frontend: Enter task details and submit form
    Frontend->>Frontend: Validate required title
    Frontend->>API: POST /api/tasks
    API->>API: Validate request payload
    API->>Store: INSERT task record
    Store-->>API: Return created task
    API-->>Frontend: 201 Created + task JSON
    Frontend->>API: GET /api/tasks
    API->>Store: SELECT tasks
    Store-->>API: Return task list
    API-->>Frontend: 200 OK + tasks JSON
    Frontend-->>User: Render updated TODO list
```
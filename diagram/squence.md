sequenceDiagram
    participant S as Student
    participant F as Frontend (React)
    participant B as Backend (Express API)
    participant DB as Database (Postgres + PostGIS)
    participant M as Map API (Mapbox/OSRM)
    participant C as Chat Service (WebSocket)

    S->>F: Register / Login
    F->>B: Send credentials
    B->>DB: Store & return anonymous username
    DB-->>B: Success + User ID
    B-->>F: Login success (User123)

    S->>F: Enter Home & Destination
    F->>B: Send route data
    B->>M: Request route geometry
    M-->>B: Return polyline
    B->>DB: Store route
    B->>DB: Fetch other routes
    B->>B: Run matching algorithm
    B-->>F: Return matched students list

    S->>F: Click on Student Icon
    F->>C: Open chat connection
    C-->>F: Real-time chat enabled

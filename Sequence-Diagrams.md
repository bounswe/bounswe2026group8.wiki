# Sequence Diagram 1
# Sequence Diagram 2
# Sequence Diagram 3
# Sequence Diagram 4

# Sequence Diagram 5 — Priority Notification & View Emergency Report

```mermaid
sequenceDiagram
    title Use Case 5: Receive and View Emergency Request

    actor User as Medical Expert (Dr. Emre)
    participant Notification as Notification Service
    participant App as Mobile App
    participant Backend as Backend Server
    participant Map as Map Service

    Notification ->> App: Push emergency notification
    App ->> User: Display priority notification

    User ->> App: Tap notification
    App ->> Backend: Request emergency report

    Backend -->> App: Emergency details (description, urgency, location)

    App ->> Map: Request map data
    Map -->> App: Map with emergency location

    App ->> User: Display Emergency Report Page
```
# Sequence Diagram 6 - Respond to Emergency Request
```mermaid
sequenceDiagram
title Use Case 6: Respond to Emergency Request

actor User as Medical Expert (Dr. Emre)
participant App as Mobile App
participant Backend as Backend Server
participant DB as Database

User->>App: View Emergency Report Page

User->>App: Scroll to comment section
User->>App: Write comment "I am on my way to help"
User->>App: Submit comment

App->>Backend: Send comment(requestID, text)

Backend->>DB: Store comment
DB-->>Backend: Success

Backend->>Backend: Update request status "Medical Expert Responding"

Backend-->>App: Confirmation

App-->>User: Display status tag "Medical Expert Responding"
```

# Sequence Diagram 7
# Sequence Diagram 8
# System design — proposal

[English](system-design.en.md) · [Türkçe](system-design.tr.md)

This document describes M01 design targets, not the current implementation. Service boundaries and models will be validated during development.

## 1. System context

```mermaid
flowchart LR
    U[Observer] --> CE[CosmicEye]
    CE --> NASA[NASA / JPL data]
    CE --> W[Weather data provider]
    CE --> N[Notification provider]
```

## 2. Modular monolith

```mermaid
flowchart LR
    U[Postman / UI] --> C
    subgraph App[Spring Boot modular monolith]
      C[REST controllers] --> S[Application services]
      S --> H[RestClient adapters]
      S --> R[Repository ports]
    end
    H --> E[External APIs]
    R --> D[(PostgreSQL - M04)]
```

Modules follow domain boundaries. Controllers own HTTP contracts, services own business rules and clients own external integration. PostgreSQL arrives in M04.

## 3. Hybrid architecture

```mermaid
flowchart TD
    U[UI / Postman] --> A[Spring MVC application]
    A --> R[RestClient]
    A --> W[WebClient]
    R --> E[External APIs]
    W --> E
    A --> D[(PostgreSQL)]
    A --> C[(Redis cache)]
    J[Scheduled jobs] --> A
    A --> O[Outbox / publisher]
    O --> Q[RabbitMQ]
    Q --> N[Notification consumer]
```

RestClient serves simple synchronous requests; WebClient can combine independent calls. Blocking JPA calls must not execute on reactive event loops. Outbox and idempotent consumers are later reliability targets.

## 4. Event-driven microservices

```mermaid
flowchart TD
    U[React UI] --> G[API Gateway]
    G --> S[Space Data Service]
    G --> O[Observation Service]
    G --> I[Identity Service]
    G --> N[Notification Service]
    S --> NASA[NASA / JPL]
    O --> W[Weather API]
    O -->|HTTP contract| S
    S --> SD[(Space DB)]
    O --> OD[(Observation DB)]
    I --> ID[(Identity DB)]
    N --> ND[(Notification DB)]
    S -->|Events| Q[RabbitMQ]
    O -->|Events| Q
    Q --> N
```

Four services are the initial extraction target, with independent data ownership. Gateway provides routing; authorization is enforced at service trust boundaries too. Eureka, Config and OpenFeign are learning targets whose necessity depends on deployment choices.

## 5. UML — Class diagram (conceptual)

```mermaid
classDiagram
    class AstronomyController {
      +getToday()
    }
    class AstronomyService {
      +getToday() AstronomyPicture
    }
    class AstronomyClient {
      <<interface>>
      +fetchToday() AstronomyPicture
    }
    class NasaAstronomyClient {
      +fetchToday() AstronomyPicture
    }
    class AstronomyPicture {
      +LocalDate date
      +String title
      +String mediaUrl
      +String explanation
    }
    AstronomyController --> AstronomyService
    AstronomyService --> AstronomyClient
    AstronomyClient <|.. NasaAstronomyClient
    NasaAstronomyClient ..> AstronomyPicture
```

## 6. UML — Sequence diagram (planned RestClient request)

```mermaid
sequenceDiagram
    actor User
    participant C as AstronomyController
    participant S as AstronomyService
    participant A as AstronomyClient
    participant E as External API
    User->>C: GET /api/astronomy/today
    C->>S: getToday()
    S->>A: fetchToday()
    A->>E: HTTP GET
    alt Successful response
        E-->>A: JSON
        A-->>S: Mapped data
        S-->>C: Response DTO
        C-->>User: 200 OK
    else Upstream failure
        E-->>A: Error / timeout
        A-->>S: ExternalApiException
        S-->>C: Mapped error
        C-->>User: Appropriate 5xx response
    end
```

## 7. Use case overview

```mermaid
flowchart LR
    Guest[Guest] --> Browse((Browse astronomy data))
    Guest --> Sky((Check observation conditions))
    Member[Registered observer] --> Browse
    Member --> Sky
    Member --> Fav((Manage favorites))
    Member --> Notes((Record observations))
    Member --> Alert((Manage alert preferences))
```

## 8. Design decisions and validation

- Class and endpoint names are proposals.
- Read credentials from environment variables and redact secrets in logs.
- Handle timeouts, quotas and upstream failures.
- Evaluate service extraction against independent change, data ownership and operational cost.
- ER, deployment and detailed class diagrams will follow actual implementation milestones.

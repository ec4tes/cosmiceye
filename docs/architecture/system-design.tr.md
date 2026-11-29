# Sistem tasarımı — taslak

[English](system-design.en.md) · [Türkçe](system-design.tr.md)

Bu belge M01 aşamasındaki hedefleri açıklar; kodun mevcut durumunu temsil etmez. Servis sınırları ve modeller uygulama sırasında doğrulanacaktır. Diyagram etiketleri iki dilde ortak teknik terminolojiyle İngilizce tutulmuştur.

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

Modüller iş alanlarına göre ayrılır; Controller HTTP sözleşmesini, Service iş kurallarını, Client dış API iletişimini yönetir. PostgreSQL M04 aşamasında eklenir.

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

Sıralı tekil sorgularda RestClient; bağımsız çoklu sorgularda WebClient kullanılabilir. JPA bloklayan çağrıları event-loop üzerinde çalıştırmamalıdır. Outbox ve tüketici idempotency mekanizmaları güvenilir olay teslimi için sonraki aşamada tasarlanır.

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

Dört servis başlangıç hedefidir; servisler kendi verilerinin sahibi olur. Gateway yönlendirme sağlar; servisler yetkilendirmeyi kendi güven sınırlarında da uygular. Eureka, Config ve OpenFeign eğitim hedefleridir; dağıtım yaklaşımına göre gereklilikleri değerlendirilecektir.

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

## 8. Tasarım kararları ve doğrulama

- Uygulama sınıfları ve endpoint adları taslaktır.
- API anahtarları ortam değişkenlerinden alınır; hata kayıtlarında gizli bilgiler maskelenir.
- Harici çağrılarda timeout, kota ve hata yönetimi uygulanır.
- Servis çıkarma kararı bağımsız değişim, veri sahipliği ve operasyon maliyetine göre değerlendirilir.
- ER, deployment ve ayrıntılı sınıf diyagramları ilgili milestone sırasında gerçek uygulamaya göre hazırlanır.

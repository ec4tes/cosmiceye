![CosmicEye](docs/assets/cosmiceye-banner.svg)

[English](README.md) · [Türkçe](README.tr.md)

# CosmicEye

![Status](https://img.shields.io/badge/status-in_development-805ad5) ![License](https://img.shields.io/badge/license-MIT-blue)

**A Spring Boot capstone project evolving from a modular monolith to event-driven microservices.**

> Status: M01 — Project Foundation. Project management infrastructure is set up; application features and architecture below are targets, not implemented capabilities. No working product release has been announced.

## Project purpose

CosmicEye aims to help space enthusiasts discover astronomy data from multiple sources, plan sky observations and maintain a personal observation history in one place. The core problem is fragmented data: the platform will normalize external responses and present them in an understandable experience. It is also a hands-on Java and Spring Boot engineering project focused on maintainable backend development, real HTTP integrations and reasoned architectural evolution.

## Planned modules

| Module | Purpose |
| --- | --- |
| Astronomy | Astronomy images, explanations and source attribution. |
| Asteroid Tracker | Near-Earth close approaches, estimated size, speed and distance. |
| Solar Watch | Recorded solar activity and space weather events. |
| Smart Sky | Explainable observation suitability based on weather and astronomical conditions. |
| My Universe | Favorites, observation notes and personal collections. |
| Notifications | Opt-in alerts and asynchronous reports. |

## Technology stack

| Technology | Purpose | Status |
| --- | --- | --- |
| Git, GitHub, CLI | Version control and project automation | Active |
| Java, Spring Boot, Maven | Backend and build management | Planned |
| Spring MVC, RestClient, Jackson | Synchronous REST integration | Planned |
| PostgreSQL, JPA, Hibernate, Flyway | Persistence and migrations | Planned |
| WebClient, Reactor | Concurrent non-blocking HTTP | Planned |
| CompletableFuture, @Async, Scheduler | Background jobs and periodic ingestion | Planned |
| RabbitMQ | Event-driven messaging | Planned |
| Redis, Resilience4j | Caching and fault tolerance | Planned |
| Spring Security, JWT | Authentication and authorization | Planned |
| Spring Cloud Gateway, Eureka, Config, OpenFeign | Distributed service infrastructure | Planned |
| JUnit, Mockito, Testcontainers | Automated testing | Planned |
| Actuator, Micrometer, Prometheus, Grafana | Observability | Planned |
| Docker, Compose, GitHub Actions | Packaging and CI/CD | Planned |
| React, TypeScript, Three.js | Dashboard and optional 3D views | Planned |

## Target system design

The diagram below shows proposed system boundaries. See [system design](docs/architecture/system-design.en.md) for UML class and sequence drafts and all three architectural phases.

```mermaid
flowchart LR
    U[Observer] --> CE[CosmicEye]
    CE --> NASA[NASA / JPL data]
    CE --> W[Weather data provider]
    CE --> N[Notification provider]
```

## Development roadmap

| Phase | Scope |
| --- | --- |
| M01–M05 | Foundation, REST clients, astronomy integration and persistence |
| M06–M12 | Reactive HTTP, observation scoring, jobs, messaging, resilience and security |
| M13–M15 | Service extraction, Spring Cloud and distributed patterns |
| M16–M20 | Quality, observability, delivery, UI and final release |

See the [roadmap](docs/roadmap/ROADMAP.md) for 20 milestones and 200 planned learning/development tasks. Issues are published in stages.

## Project management

[Issues](https://github.com/ec4tes/cosmiceye/issues) · [Milestones](https://github.com/ec4tes/cosmiceye/milestones) · [Development Board](https://github.com/users/ec4tes/projects/2/views/1) (access may be restricted).

Backlog → Ready → In Progress → Review → Done. Each task is assessed against learning, implementation, testing and acceptance criteria.

## Getting started

```bash
git clone https://github.com/ec4tes/cosmiceye.git
cd cosmiceye
```

Build, run and environment instructions will be added after Spring Boot initialization. A runnable backend or live demo is not yet promised.

## Data sources and limitations

Candidate sources: [NASA APIs](https://api.nasa.gov/), [JPL SSD APIs](https://ssd-api.jpl.nasa.gov/), [Open-Meteo](https://open-meteo.com/). Access, quotas, licenses and schemas will be verified during integration. CosmicEye is not an official space weather warning system or impact prediction tool. Observation scoring will be an educational heuristic. Never commit API credentials.

## License

[MIT](LICENSE). External data and imagery remain subject to their source terms.

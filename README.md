# CosmicEye 🌌

**From Modular Monolith to Event-Driven Microservices**

CosmicEye is a planned personal space observation platform built as a Java and Spring Boot capstone project. It will integrate public astronomy data sources, offer observation recommendations and support personal collections and notifications.

## Status

Project planning and repository setup. The features below are targets, not implemented capabilities.

| Target module | Purpose |
| --- | --- |
| Astronomy | Astronomy pictures and source attribution |
| Asteroid | Near-Earth close approach data |
| Solar | Space weather event records |
| Smart Sky | Explainable observation suitability heuristic |
| My Universe | Personal favorites and observation notes |
| Notifications | User-selected event updates |

## Architecture roadmap

1. Modular monolith with Spring MVC and RestClient.
2. PostgreSQL persistence, reactive HTTP integration and asynchronous jobs.
3. Event-driven messaging, caching, security and resilience.
4. Extract independent services where justified; Gateway, discovery and service-to-service contracts.
5. Testing, observability, Docker, CI and React UI.

See the [200-issue learning roadmap](docs/roadmap/ROADMAP.md). Each issue includes theory, implementation, test criteria, interview questions and references. Technologies are added when justified; optional features may be deferred.

## Development setup

Repository automation requires Git, GitHub CLI and Windows PowerShell. See [KURULUM.md](KURULUM.md) for the current setup. Application build and run commands will be documented after the Spring Boot project is initialized.

## Data and limitations

API availability, access terms and schemas will be verified during M03. CosmicEye is an educational application, not an official space weather warning system, asteroid impact predictor or safety-critical forecast service. Never commit credentials.

## License

MIT — see LICENSE in the repository. External data and images retain their respective source terms.

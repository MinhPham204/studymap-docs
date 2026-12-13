# studymap-docs

Documentation of [StudyMap](https://github.com/MinhPham204/studymap-platform), a learning platform built around visual roadmaps. It covers requirements, design and usage; the source code is in the repositories listed below.

Documents are written in Vietnamese or English. Some use the project's earlier names, MeMap and TechMap, and the original directory names of the services.

## Start here

| If you want to | Read |
| --- | --- |
| Understand what the product does | [Business requirements](business/MEMAP_FEATURES_BUSINESS_REQUIREMENTS.md) (Vietnamese) |
| Use the application | [User manual](user-manual/README.md) (Vietnamese) |
| See how the system is built | [System overview diagram](class-diagrams/00-system-overview.md) and the [platform README](https://github.com/MinhPham204/studymap-platform#architecture) |
| Run it locally | [Platform setup guide](https://github.com/MinhPham204/studymap-platform#getting-started) |

## Design documents

| Document | Content |
| --- | --- |
| [Class diagrams](class-diagrams) | One document per service and frontend, plus [entity relationships](class-diagrams/11-entity-relationships.md) |
| [Sequence diagrams](sequence-diagram) | 27 use cases, from login to AI roadmap generation |
| [Database diagrams](erd) | Entity diagrams of the profile, roadmap, payment, storage and notification services |
| [Draft and publish](guides/ROADMAP_EDITOR_DRAFT_PUBLISH.md) | How roadmap drafts and published versions work |
| [Account access revocation](ACCOUNT_ACCESS_REVOCATION.md) | What happens when an account is disabled |
| [Service communication](SERVICE_COMMUNICATION.md) | REST, gRPC, Redis Streams, RabbitMQ and SSE |
| [Asynchronous roadmap generation](ASYNC_ROADMAP_GENERATION.md) | Design of the AI generation job |

## Service documents

| Service | Documents | Source code |
| --- | --- | --- |
| Gateway | [api-gateway](api-gateway) | [studymap-gateway](https://github.com/MinhPham204/studymap-gateway) |
| Profile | [profile-service](profile-service) | [studymap-profile](https://github.com/MinhPham204/studymap-profile) |
| Roadmap and learning | [roadmap-service](roadmap-service) | [studymap-roadmap](https://github.com/MinhPham204/studymap-roadmap) |
| AI | [roadmap-ai-service](roadmap-ai-service) | [studymap-ai](https://github.com/MinhPham204/studymap-ai) |
| Payment | [payment-service](payment-service) | [studymap-payment](https://github.com/MinhPham204/studymap-payment) |
| Storage | [storage-service](storage-service) | [studymap-storage](https://github.com/MinhPham204/studymap-storage) |
| Notification | [notification-service](notification-service) | [studymap-notification](https://github.com/MinhPham204/studymap-notification) |
| Collaboration | [hocuspocus-server](hocuspocus-server) | [studymap-collab](https://github.com/MinhPham204/studymap-collab) |
| Web application | [memap-frontend](memap-frontend) | [studymap-web](https://github.com/MinhPham204/studymap-web) |
| Admin panel | [memap-admin-frontend](memap-admin-frontend) | [studymap-admin](https://github.com/MinhPham204/studymap-admin) |

Each service also publishes its current API in Swagger UI. With the stack running, all of them are at http://localhost:8090/swagger-ui.html.

## Planning and reports

[implementation-plan](implementation-plan) holds the delivery phases, decisions and acceptance reports, and [reports](reports) holds analysis notes. They record how the features were planned and checked at the time.

## How current are these documents?

The README of each service repository and the code describe the current behaviour. Some documents here were written for earlier designs and are kept as project history:

- `identity-service`, `learning-service` and `file-service` describe services that no longer run on their own. Login is now handled by Keycloak and the profile service, learning is part of the roadmap service, and files are handled by the storage service.
- [ARCHITECTURE.md](ARCHITECTURE.md), [GETTING_STARTED.md](GETTING_STARTED.md), [DEPLOYMENT.md](DEPLOYMENT.md), [INDEX.md](INDEX.md) and the images in [image-architect](image-architect) still mention MySQL or removed services.
- [docker-compose.yml](docker-compose.yml) in this repository is a reference copy. Use the Compose files in the platform repository.

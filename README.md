# MeMap — Architecture & Services Reference

MeMap (TechMap) is a visual learning roadmap platform with collaborative editing, quizzes, AI assistance, notifications, file storage, and credit/subscription payments.

This repository contains **documentation**, not service source trees. The [StudyMap integration repository](https://github.com/MinhPham204/StudyMap) includes this repository as the `docs` submodule alongside the service repositories. Each StudyMap submodule entry pins a specific commit.

This overview was checked against the code and Compose files in the StudyMap workspace on **2026-10-22**. Detailed documents have different update histories: use current service code and StudyMap root configuration to resolve conflicts. In particular, `INDEX.md` still describes Payment as removed; **Payment is active** in the current stack.

## Documentation map

| Topic | Documents |
| --- | --- |
| Architecture and integrations | [Architecture](ARCHITECTURE.md), [service communication](SERVICE_COMMUNICATION.md), [gRPC troubleshooting](GRPC_TROUBLESHOOTING.md) |
| APIs and errors | [API overview](API.md), [error code reference](ERROR_CODES.md) |
| Setup and deployment | [Getting started](GETTING_STARTED.md), [deployment](DEPLOYMENT.md), [local Keycloak / shared database notes](KEYCLOAK_LOCAL_SHARED_DB.md) |
| Authentication | [Refresh token workflow](REFRESH_TOKEN_WORKFLOW.md) |
| AI generation | [Asynchronous roadmap generation](ASYNC_ROADMAP_GENERATION.md) |
| Product and user guidance | [Business requirements](business/MEMAP_FEATURES_BUSINESS_REQUIREMENTS.md), [user manual](user-manual/README.md) |
| Additional document index | [INDEX.md](INDEX.md) — includes historical service descriptions |

For the current local startup procedure, use **Getting started locally** in the [StudyMap root README](https://github.com/MinhPham204/StudyMap#readme). Older setup/deployment documents above are supplementary references.

## Architecture

```mermaid
flowchart TB
    Frontend[React frontend :5173] --> Gateway[Spring Cloud Gateway MVC :8090]
    Admin[Next.js admin :4000] --> Gateway
    Frontend --> Keycloak[Keycloak / tech_map]
    Admin --> Keycloak
    Gateway --> Keycloak
    Gateway --> Profile[Profile :8082]
    Gateway --> Roadmap[Roadmap :8083]
    Gateway --> AI[Roadmap AI :8085]
    Gateway --> Notification[Notification :8091]
    Gateway --> Payment[Payment :8087]
    Gateway --> Storage[Storage :8088]
    Frontend <-->|WebSocket / Y.js| Hocuspocus[Hocuspocus :1234]
    Profile --> PostgreSQL[(memap-postgres / profile-db)]
    AI --> PostgreSQL
    Roadmap --> MongoDB[(memap-mongo)]
    AI --> MongoDB
    Notification --> MongoDB
    Payment --> MongoDB
    Storage --> MongoDB
    Hocuspocus --> MongoDB
    Storage --> MinIO[MinIO]
    AI --> Providers[OpenAI / Tavily]
    Payment --> PayOS[PayOS live checkout]
```

Redis supplies caching, streams, and Pub/Sub. RabbitMQ carries asynchronous integration events. Spring Boot Admin monitors registered services.

### Communication and authentication

- External HTTP clients call Gateway routes `/profile/**`, `/roadmap/**`, `/ai/**`, `/notification/**`, `/payment/**`, and `/storage/**`. Gateway rewrites `/roadmap/**` to the Roadmap service context `/road-map/**`.
- gRPC servers run in Profile (9082), Roadmap (9083), and Storage (9088). Roadmap calls Profile/Storage; AI and Storage call Roadmap. Root Compose publishes only Roadmap's gRPC port to the host.
- The frontend connects directly to Hocuspocus on port 1234. Hocuspocus publishes `DOCUMENT_UPDATED` to Redis stream `roadmap-document-updates`; Roadmap consumes the events and persists document changes.
- Notification consumes `notification_stream`, persists notifications in MongoDB, and uses Redis channels `user_notif:{userId}` to deliver SSE updates. Its configuration includes retry and a dead-letter stream.
- Gateway and Payment configure Keycloak issuer/JWKS validation. Profile, Roadmap, AI, Notification, and Storage use `TrustedGatewayJwtDecoder`: they parse forwarded JWT claims without independently verifying the signature and rely on the gateway's validation.
- The React frontend uses its custom provider around `keycloak-js`; its API interceptor sends the adapter's current token as `Authorization: Bearer ...`. Dependency listings alone do not describe the active authentication implementation.
- Some internal HTTP endpoints use shared API keys. Match configured keys between the calling and receiving services.

## Current services

Framework versions come from current service manifests. Ports are local host HTTP/WebSocket ports, except where gRPC is explicitly listed.

| Service | Port | Stack | Data | Documentation |
| --- | --- | --- | --- | --- |
| `api-gateway` | 8090 | Java 21, Spring Boot 4.0.2, Gateway MVC | None | [Gateway](api-gateway/README.md) |
| `profile-service` | 8082 | Java 21, Spring Boot 3.5.4, JPA | PostgreSQL `profile-db`, Redis | [Profile](profile-service/README.md) |
| `roadmap-service` | 8083; gRPC 9083 | Java 21, Spring Boot 3.5.4 | MongoDB `roadmap-db`, Redis | [Roadmap](roadmap-service/README.md) |
| `roadmap-ai-service` | 8085 | Java 21, Spring Boot 3.4.11, Spring AI 1.1.0 | MongoDB `roadmap-ai-db`, PostgreSQL `profile-db`, Redis | [Roadmap AI](roadmap-ai-service/README.md) |
| `notification-service` | 8091 | Java 21, Spring Boot 3.5.4 | MongoDB `notification-db`, Redis | [Notification](notification-service/README.md) |
| `payment-service` | 8087 | Java 21, Spring Boot 3.5.4, PayOS live | MongoDB `payment-db`, Redis | [Payment](payment-service/README.md) |
| `storage-service` | 8088 | Java 21, Spring Boot 3.5.10 | MongoDB `storage-db`, MinIO; optional local file backend | [Storage](storage-service/README.md) |
| `hocuspocus-server` | 1234 | Node.js, TypeScript, Hocuspocus 3, Y.js | MongoDB `roadmap-db`, Redis | [Hocuspocus](hocuspocus-server/README.md) |
| `spring-boot-admin-server` | 8095 | Java 21, Spring Boot 3.5.4, Spring Boot Admin | None | [Source repository](https://github.com/MinhPham204/spring-boot-admin-server/tree/main) |
| `memap-frontend` | 5173 | React 19, Vite 7, TypeScript | Backend APIs | [Frontend](memap-frontend/README.md) |
| `memap-admin-frontend` | 4000 | Next.js 16 canary, React 18, Ant Design 6 | Backend APIs | [Admin frontend](memap-admin-frontend/README.md) |

The notification source repository/submodule directory is spelled `notification-serice`; its Compose service and documentation directory use `notification-service`.

The root stack does not run separate `identity-service`, `learning-service`, or `file-service` containers. Their document folders describe earlier designs. Current identity flows use Keycloak/Profile; learning code lives in Roadmap; file handling lives in Storage. A documentation folder does not imply an active standalone service.

## Shared infrastructure

This table refers to **StudyMap root** `docker-compose.yml`, plus `docker-compose.dev.yml` for local Keycloak.

| Compose service | Container / image | Host port -> container port | Purpose |
| --- | --- | --- | --- |
| `mongodb` | `memap-mongo`, `mongo:7` | `127.0.0.1:27017` -> 27017 | Five application MongoDB databases; replica set `rs0` |
| `profile-db` | `memap-postgres`, `pgvector/pgvector:pg17` | `127.0.0.1:5433` -> 5432 | Profile tables, AI chat, vector embeddings |
| `redis` | `redis:6.0` | 6382 -> 6379 | Cache, streams, Pub/Sub |
| `rabbitmq` | `rabbitmq:4.1.6-management-alpine` | 5672; management 15672 | AMQP messaging |
| `minio` | `pgsty/silo:RELEASE.2026-10-26T00-00-00Z` | 9000; console 9001 | S3-compatible object storage |
| `keycloak` (dev override) | `quay.io/keycloak/keycloak:26.8.0` | `127.0.0.1:8080` -> 8080 | Realm `tech_map`, users, clients, roles |

There is **no MySQL service** in the current root stack. Keycloak is added by the development override. The root files do not start the two frontends or n8n.

### Database ownership

- One MongoDB container hosts `roadmap-db`, `roadmap-ai-db`, `notification-db`, `payment-db`, and `storage-db`. Hocuspocus shares `roadmap-db` with Roadmap. An unused MongoDB database may not appear until collections/data exist.
- One PostgreSQL database, `profile-db`, is shared by Profile and AI. Profile uses `public.users` and `public.invitation`; AI uses schema `ai` (`chat_sessions`, `chat_messages`, `vector_store`) and `public.spring_ai_chat_memory`.
- Keycloak development data uses its own named volume. Keycloak identities and Profile's application rows are separate records.
- Docker volumes retain existing data. Editing `POSTGRES_DB` or a MongoDB URI does not rename or migrate a populated database.

Readable definitions live in the **service source repositories**, under these StudyMap-relative paths:

| Objects | Source path |
| --- | --- |
| Profile PostgreSQL tables | `profile-service/src/main/resources/db/postgres/profile-db.sql` |
| AI schema and JDBC chat memory | `roadmap-ai-service/src/main/resources/db/postgres/ai-schema.sql`, `ai-chat-memory.sql` and the adjacent `README.md` |
| Notification collections/templates | `notification-serice/src/main/resources/db/mongo/init-notification-db.js` |
| Payment MongoDB definition | `payment-service/src/main/resources/db/mongo/database.js` |
| Roadmap MongoDB definition | `roadmap-service/src/main/resources/db/mongo/roadmap-db.js` |
| Storage MongoDB definition | `storage-service/src/main/resources/db/mongo/storage-db.js` |
| Roadmap AI MongoDB definition | `roadmap-ai-service/src/main/resources/db/mongo/roadmap-ai-db.js` |

These describe schemas, not data backups. Their execution behavior differs: read the file headers. Spring Boot does not automatically run these files merely because they are under `resources/db`.

## Running locally

Use the **StudyMap checkout**, with service submodules initialized. The Compose file in **this docs repository** is a legacy reference: its build/env paths assume service source folders, it includes a separate Learning service and n8n, and it does not describe the current root stack. Use StudyMap root Compose for the current stack.

Before the first application start with empty volumes, follow the StudyMap README steps to initialize MongoDB replica set `rs0` and create the PostgreSQL AI schema/extensions. The MongoDB ping health check does not initialize a replica set. The object-storage service uses the pinned PGSTY Silo image, a maintained MinIO-compatible fork, and Compose downloads it when missing. Configure root/service environment files before running Compose.

From the StudyMap root, after that initial preparation:

```powershell
git submodule update --init --recursive
docker compose -f docker-compose.yml -f docker-compose.dev.yml config --quiet
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d --build
docker compose -f docker-compose.yml -f docker-compose.dev.yml ps
```

After Profile is healthy and its tables exist:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File keycloak/seed-dev-profiles.ps1
```

This creates matching application profiles for the imported local Keycloak users without overwriting existing rows. Application accounts `student.dev`, `teacher.dev`, and `admin.dev` use password `DevPassword123!`. The local Keycloak administrator is `admin` / `local-admin-password`. These credentials belong to the development realm.

### Frontend development

Root Compose does not start the frontends. Node 22.12+ satisfies the current Vite/Next engine requirements. Configure `.env.local` using the settings below, then run in separate terminals from StudyMap root:

```powershell
npm --prefix memap-frontend install
npm --prefix memap-frontend run dev -- --port 5173 --strictPort
```

```powershell
npm --prefix memap-admin-frontend install
npm --prefix memap-admin-frontend run dev
```

Local Keycloak clients are `memap-frontend` and `memap-admin`, with redirect URLs for ports 5173 and 4000. Restart frontend dev servers after environment changes.

### Java services outside Docker

Use Java 21 and the service's Maven wrapper. Run from its source directory, not its documentation directory. On Windows use `./mvnw.cmd`; on Unix use `./mvnw`.

```powershell
./mvnw.cmd test
./mvnw.cmd package -DskipTests
```

For example, Profile's development profile can be selected with `./mvnw.cmd -Pdev spring-boot:run`. Host-run services need host-reachable addresses and the correct environment/profile settings; Docker service names are for containers on the Compose network.

## API documentation

Gateway aggregates Swagger at [localhost:8090/swagger-ui.html](http://localhost:8090/swagger-ui.html).

Direct service URLs include each servlet context path:

| Service | Direct Swagger UI | Direct OpenAPI JSON |
| --- | --- | --- |
| Profile | [Swagger](http://localhost:8082/profile/swagger-ui.html) | [OpenAPI](http://localhost:8082/profile/api-docs) |
| Roadmap | [Swagger](http://localhost:8083/road-map/swagger-ui.html) | [OpenAPI](http://localhost:8083/road-map/api-docs) |
| Roadmap AI | [Swagger](http://localhost:8085/ai/swagger-ui.html) | [OpenAPI](http://localhost:8085/ai/v3/api-docs) |
| Notification | [Swagger](http://localhost:8091/notification/swagger-ui.html) | [OpenAPI](http://localhost:8091/notification/v3/api-docs) |
| Payment | [Swagger](http://localhost:8087/payment/swagger-ui.html) | [OpenAPI](http://localhost:8087/payment/api-docs) |
| Storage | [Swagger](http://localhost:8088/storage/swagger-ui.html) | [OpenAPI](http://localhost:8088/storage/api-docs) |

Through Gateway, Roadmap uses `/roadmap/` rather than `/road-map/`; for example, `/roadmap/api-docs`.

## Configuration reference

These are selected current settings, **not an exhaustive list of mandatory variables**. Defaults, profiles, and integrations determine which values are required. Service application settings and configuration classes remain authoritative.

| Component | Selected environment variables |
| --- | --- |
| Root Compose interpolation | `POSTGRES_PASSWORD`, `POSTGRES_USERNAME`, `KEYCLOAK_IDP_URL`, `KEYCLOAK_REALM`, `KEYCLOAK_ISSUER_URI`, `KEYCLOAK_JWK_SET_URI` |
| Shared MinIO (`.env.minio`) | `MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD` |
| Gateway | `KEYCLOAK_ISSUER_URI`, `KEYCLOAK_JWK_SET_URI`, `PROFILE_SERVICE_URI`, `ROADMAP_SERVICE_URI`, `AI_SERVICE_URI`, `NOTIFICATION_SERVICE_URI`, `PAYMENT_SERVICE_URI`, `STORAGE_SERVICE_URI` |
| Profile | `POSTGRES_DATASOURCE_URL`, `POSTGRES_USERNAME`, `POSTGRES_PASSWORD`, `KEYCLOAK_IDP_URL`, `KEYCLOAK_REALM`, `KEYCLOAK_CLIENT_ID`, `KEYCLOAK_CLIENT_SECRET`, `REDIS_HOST`, `REDIS_PORT`, `EMAIL`, `EMAIL_PASSWORD` |
| Roadmap | `MONGODB_URL`, `REDIS_HOST`, `REDIS_PORT`, `NOTIFICATION_STREAM_KEY`, `STORAGE_REST_URL`, `STORAGE_INTERNAL_API_KEY`, `PROFILE_REST_URL`, `PROFILE_INTERNAL_API_KEY`, `PAYMENT_REST_URL`, `PROFILE_GRPC_ADDRESS`, `STORAGE_GRPC_ADDRESS`, `ROADMAP_LIMIT_FREE`, `ROADMAP_LIMIT_PRO`, `ROADMAP_LIMIT_ENTERPRISE` |
| Roadmap AI | `MONGODB_URL`, `POSTGRES_URL`, `POSTGRES_USERNAME`, `POSTGRES_PASSWORD`, `POSTGRES_AI_SCHEMA`, `PGVECTOR_SCHEMA`, `OPENAI_API_KEY`, `OPENAI_MODEL`, `TAVILY_API_KEY`, `REDIS_HOST`, `REDIS_PORT`, `RABBITMQ_HOST`, `RABBITMQ_PORT`, `RABBITMQ_USERNAME`, `RABBITMQ_PASSWORD` |
| Notification | `MONGODB_URI`, `MONGODB_INITIALIZE_ON_STARTUP`, `REDIS_HOST`, `REDIS_PORT`, `INTERNAL_API_KEY`, `SSE_TIMEOUT_MS`, `STREAM_NAME`, `GROUP_NAME`, `CONSUMER_NAME`, `MAX_RETRIES`, `DLQ_STREAM_NAME` |
| Payment | `MONGO_URI`, `KEYCLOAK_ISSUER_URI`, `KEYCLOAK_JWK_SET_URI`, `REDIS_HOST`, `REDIS_PORT`, `RABBITMQ_HOST`, `RABBITMQ_PORT`, `RABBITMQ_USERNAME`, `RABBITMQ_PASSWORD`, `PAYOS_CLIENT_ID`, `PAYOS_API_KEY`, `PAYOS_CHECKSUM_KEY`, `PAYOS_RETURN_URL`, `PAYOS_CANCEL_URL`, `INTERNAL_API_KEY`, `PAYMENT_PRO_AMOUNT_VND`, `PAYMENT_PRO_ACTIVE` |
| Storage | `STORAGE_MONGO_URI`, `STORAGE_MINIO_ENDPOINT`, `MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD`, `STORAGE_MINIO_ACCESS_KEY`, `STORAGE_MINIO_SECRET_KEY`, `STORAGE_MINIO_BUCKET`, `STORAGE_BASE_URL`, `STORAGE_GRPC_PORT`, `ROADMAP_GRPC_ADDRESS`, `INTERNAL_API_KEY`, `STORAGE_INTERNAL_API_KEY`, `PAYMENT_SERVICE_URL` |
| Hocuspocus | `MONGODB_URL`, `REDIS_HOST`, `REDIS_PORT`, `REDIS_STREAM_KEY`, `HOCUSPOCUS_PORT` |
| React frontend (`.env.local`) | `VITE_MEMAP_BACKEND_API`, `VITE_MEMAP_HOCUSPOCUS_WS_URL`, `VITE_KEYCLOAK_URL`, `VITE_KEYCLOAK_REALM`, `VITE_KEYCLOAK_CLIENT_ID` |
| Admin frontend (`.env.local`) | `NEXT_PUBLIC_PROFILE_BASE_URL` (or fallback `NEXT_PUBLIC_API_BASE_URL`), `NEXT_PUBLIC_KEYCLOAK_URL`, `NEXT_PUBLIC_KEYCLOAK_REALM`, `NEXT_PUBLIC_KEYCLOAK_CLIENT_ID` |

Many backends also configure `SPRING_BOOT_ADMIN_URL` and a service-specific advertised URL. Read the corresponding application settings for exact names.

- Root `.env` supplies Compose interpolation; a service's `env_file` does not supply it. Environment files are currently tracked in StudyMap/service repositories, so do not assume `.env` files are ignored.
- Compose `environment` entries override `env_file`. The development override changes relevant Gateway/Keycloak URLs.
- Storage and MinIO load the shared `.env.minio`. Storage resolves `MINIO_ROOT_USER` / `MINIO_ROOT_PASSWORD` before legacy access/secret-key variables.
- Containers use MongoDB `mongodb:27017`, PostgreSQL `memap-postgres:5432`, Redis `redis:6379`, and MinIO `minio:9000`. Host-run services use `localhost:27017`, `localhost:5433`, `localhost:6382`, and `localhost:9000`.
- Local public issuer is `http://localhost:8080/realms/tech_map`; container-side JWKS is `http://keycloak:8080/realms/tech_map/protocol/openid-connect/certs`.
- React local API/WebSocket values are `http://localhost:8090` and `ws://localhost:1234`. Admin's local API base is `http://localhost:8090`. Both clients use realm `tech_map` at `http://localhost:8080`.
- AI uses OpenAI chat (default `gpt-4o-mini`) and embeddings (`text-embedding-3-small`), Tavily research, PostgreSQL pgvector, and JDBC chat memory. Groq/Gemini/Pinecone are not the current configured providers.

## Implementation conventions and errors

Services do not all implement the same package layout or persistence conventions. Payment uses explicit domain/application/infrastructure layers; other services contain controller/service/repository/entity packages. Follow the service being changed.

- `ApiResponse<T>` commonly defaults to success code `1000`, but payload naming differs: Payment uses `data`; Profile/Storage use `result`. Some endpoints return streams/files or other response types.
- Error codes are declared in service-specific `ErrorCode` enums. A single global range table does not cover every current service; check the source enum and exception handler.
- Timestamps vary: Profile's `User.joinAt` uses `LocalDateTime`, while AI chat audit fields use `Instant`.
- Tables/collections do not universally use `tbl_`. Profile uses `users` / `invitation`; Payment has `tbl_` MongoDB collection names.
- Readable database files are not a shared Flyway migration system. Current development settings use Hibernate schema updates and service-specific MongoDB/Spring AI initializers where configured.
- Constructor injection, Lombok, MapStruct, and pagination defaults are service-specific; verify actual usage rather than treating them as universal enforced rules.

## Documentation submodule updates

This repository's `.github/workflows/notify-studymap.yml` runs after pushes to `main` or manually. With `STUDYMAP_DISPATCH_TOKEN` configured, it sends `docs-main-updated` to `MinhPham204/StudyMap`. Without the secret it warns and skips sending.

StudyMap's `update-docs-submodule.yml` and `scripts/update-docs-submodule.sh` resolve Docs `main` and update the `docs` gitlink on **StudyMap's default branch**. They support scheduled checks every 15 minutes and manual runs. Unchanged pointers create no commit. Publish the sender on Docs `main` and the updater/helper on StudyMap's default branch to activate this workflow; branch rules must permit the bot's update.

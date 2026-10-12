# Local learning demo

The demo adds 4 shared roadmaps (3 public), 3 categories and 3 flashcard sets with
8 cards each. The topics are Web fundamentals, Java backend and SQL/PostgreSQL.
The fourth roadmap is a private group revision plan shared with the learner.

The seed targets the learner's Keycloak UUID, not their display name. The learner
must already exist in realm `tech_map` with role `STUDENT`. The owner must have an
existing profile in PostgreSQL. The current local demo uses the existing admin
profile as author; no additional Keycloak accounts or roles are created.

## Seed

Run from the repository root in PowerShell. Substitute the actual Keycloak UUIDs
and learner metadata; these are not passwords.

```powershell
./scripts/seed-learning-demo.ps1 `
  -StudentId YOUR_STUDENT_KEYCLOAK_UUID `
  -OwnerId YOUR_OWNER_KEYCLOAK_UUID `
  -Username student-test `
  -Email YOUR_STUDENT_EMAIL `
  -FirstName YOUR_FIRST_NAME `
  -LastName YOUR_LAST_NAME
```

The script creates a missing learner profile in the local PostgreSQL database.
It does not update an existing profile, change Keycloak permissions or passwords,
or create study sessions. It uses stable document IDs and insert-only upserts, so
rerunning it preserves existing content and learning progress.

Default containers: `profile-service-profile-db-1` and `memap-mongo`. Override
`-PostgresContainer`, `-PostgresUser`, `-MongoContainer`, or `-DockerNetwork` when
using different names. Both database containers must be running.

## Start services

```powershell
docker start memap-keycloak profile-service-profile-db-1 memap-mongo
docker compose -f docker-compose.yml -f docker-compose.auth.yml up -d --build api-gateway roadmap-service hocuspocus-server
```

The seed connects `memap-mongo` to `memap-org-all-repo_memap-network`. This connection
persists across container restarts. If the MongoDB container or Compose network
is recreated, rerun the seed to reconnect it.

Use the Compose override for subsequent starts: roadmap and Hocuspocus connect
directly to `memap-mongo:27017/roadmap_service`. The base Compose file uses the
host address, which may reach a different MongoDB installation on Windows.

## View

Sign into the user frontend as the seeded learner and refresh the page:

- `/dashboard`: 4 roadmaps in the shared section. Students do not own these roadmaps.
- `/community`: 3 public roadmaps.
- `/flashcards/student`: 3 available sets, 24 cards total. New sets have no study progress.

The sample is for local development. Payment and AI are not needed to browse and
study this content. Roadmap creation may still call the payment service to check
plan limits.

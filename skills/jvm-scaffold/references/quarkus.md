# Quarkus

Generator: `https://code.quarkus.io`

## Step 4 — Fetch code.quarkus.io metadata

WebFetch `https://code.quarkus.io/api/streams` and extract:
- **Latest stable Quarkus version**: the entry where `recommended` is `true` and `status` is `FINAL`. Use its `quarkusCoreVersion`.
- **Supported Java versions**: from the recommended stream's `javaCompatibility` object — note the `recommended` Java version.

If the fetch fails, proceed — Step 5 handles the fallback.

## Step 5 — Determine the tech stack

Before generating anything, infer the right choices from the task context. Ask if the user hasn't been clear.

### Language

| Signal | Choice |
|---|---|
| User says "Java" or doesn't specify (default) | `java` |
| User says "Kotlin" explicitly | `kotlin` — automatically add `quarkus-kotlin` to extensions |

### Build tool

| Signal | Choice |
|---|---|
| User says "Gradle" or doesn't specify for Java (default) | `GRADLE` |
| User says "Kotlin" or "Gradle Kotlin DSL" (default for Kotlin) | `GRADLE_KOTLIN_DSL` |
| User says "Maven" explicitly | `MAVEN` |

### Java version

| Metadata available | User specified | Action |
|---|---|---|
| yes | no | use `javaCompatibility.recommended` from the recommended stream |
| yes | yes, supported | use user's value |
| yes | yes, **not** supported | warn and confirm before proceeding |
| no | no | fall back to `21` |
| no | yes | trust user; note at end that version was not validated |

### Quarkus version

| Metadata available | User specified | Action |
|---|---|---|
| yes | no | use `quarkusCoreVersion` from the recommended stream |
| yes | yes | use user's value |
| no | no | fall back to `3.34.6` |
| no | yes | trust user; note at end that version was not validated |

### Extensions

Map the task description to extension IDs. After selecting from the table, verify each ID exists in `https://code.quarkus.io/api/extensions?platformOnly=true` — the fetched JSON is the source of truth. If a selected ID is not found, flag it to the user before proceeding.

| Task / technology mentioned | Extension ID(s) |
|---|---|
| REST API / HTTP endpoints (reactive, default) | `quarkus-rest`, `quarkus-rest-jackson` |
| REST API / HTTP endpoints (classic JAX-RS) | `quarkus-resteasy`, `quarkus-resteasy-jackson` |
| REST API with Kotlin serialization | `quarkus-rest`, `quarkus-rest-kotlin-serialization` |
| REST client (reactive) | `quarkus-rest-client`, `quarkus-rest-client-jackson` |
| Validation (Bean Validation / JSR-380) | `quarkus-hibernate-validator` |
| JPA / relational DB with Panache | `quarkus-hibernate-orm`, `quarkus-hibernate-orm-panache` |
| JPA / Panache (Kotlin) | `quarkus-hibernate-orm-panache-kotlin` |
| Reactive DB / Hibernate Reactive + Panache | `quarkus-hibernate-reactive-panache` |
| Reactive DB / Panache (Kotlin) | `quarkus-hibernate-reactive-panache-kotlin` |
| PostgreSQL | `quarkus-hibernate-orm-panache`, `quarkus-jdbc-postgresql` |
| MySQL | `quarkus-hibernate-orm-panache`, `quarkus-jdbc-mysql` |
| H2 in-memory database | `quarkus-hibernate-orm-panache`, `quarkus-jdbc-h2` |
| Flyway migrations | `quarkus-flyway` |
| Liquibase migrations | `quarkus-liquibase` |
| MongoDB | `quarkus-mongodb-panache` |
| MongoDB (Kotlin) | `quarkus-mongodb-panache-kotlin` |
| Redis cache | `quarkus-redis-client` |
| Kafka / reactive messaging | `quarkus-messaging-kafka` |
| Security / OIDC / OAuth2 resource server | `quarkus-oidc` |
| JWT bearer auth | `quarkus-smallrye-jwt` |
| GraphQL | `quarkus-smallrye-graphql` |
| gRPC | `quarkus-grpc` |
| API docs / OpenAPI / Swagger UI | `quarkus-smallrye-openapi` |
| Health checks / liveness / readiness | `quarkus-smallrye-health` |
| Metrics / Micrometer | `quarkus-micrometer` |
| Prometheus scraping | `quarkus-micrometer`, `quarkus-micrometer-registry-prometheus` |
| Scheduled tasks / cron | `quarkus-scheduler` |
| Application data caching | `quarkus-cache` |
| WebSockets | `quarkus-websockets-next` |
| Kotlin support | `quarkus-kotlin` _(added automatically when language = Kotlin)_ |

For Kotlin projects, always include `quarkus-kotlin` regardless of other selections.

## Step 6 — Download and unzip

The `code.quarkus.io/d` endpoint is a GET request with query parameters. The response is a zip file that contains a **wrapping folder** named after the artifactId.

```bash
GROUP_ID="com.example"              # from Step 3
ARTIFACT_ID="demo-service"          # from Step 3
BUILD_TOOL="GRADLE"                 # MAVEN | GRADLE | GRADLE_KOTLIN_DSL
JAVA_VERSION="21"
# Build &e= query segments for each extension (one per extension)
EXTENSIONS="e=quarkus-rest&e=quarkus-rest-jackson&e=quarkus-smallrye-health"

curl -sL \
  "https://code.quarkus.io/d?g=${GROUP_ID}&a=${ARTIFACT_ID}&b=${BUILD_TOOL}&j=${JAVA_VERSION}&${EXTENSIONS}" \
  -o "${ARTIFACT_ID}.zip"
```

Verify the download succeeded: `file "${ARTIFACT_ID}.zip"` — it should report a Zip archive.
If `file` reports HTML or ASCII text, print the file content — the API returned an error. Fix the parameters and retry.

The zip always contains a wrapping folder named after the artifactId.

**Root mode** — extract, then promote contents to the current directory:
```bash
unzip -q "${ARTIFACT_ID}.zip"
cp -a "${ARTIFACT_ID}/." .
rm -rf "${ARTIFACT_ID}"
rm "${ARTIFACT_ID}.zip"
ls -la .
```

**Subproject mode** — the wrapping folder becomes the subproject directly:
```bash
unzip -q "${ARTIFACT_ID}.zip"
rm "${ARTIFACT_ID}.zip"
ls -la "${ARTIFACT_ID}"
```

## How to run

Dev mode: `./gradlew quarkusDev` (Gradle) or `./mvnw quarkus:dev` (Maven)

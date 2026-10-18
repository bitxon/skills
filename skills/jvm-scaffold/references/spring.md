# Spring Boot

Generator: Spring Initializr `https://start.spring.io`

## Step 4 — Fetch start.spring.io metadata

WebFetch `https://start.spring.io/metadata/client` and extract:
- **Latest stable Spring Boot version**: first entry in `bootVersion.values` whose `id` does not contain `SNAPSHOT`, `RC`, or `M` (milestone). Normalize version (Remove `.RELEASE`) `4.0.6.RELEASE` becomes `4.0.6`
- **Supported Java versions**: full list of `id` values from `javaVersion.values`

If the fetch fails, proceed — Step 5 handles the fallback.

## Step 5 — Determine the tech stack

Before generating anything, infer the right choices from the task context. Ask if the user hasn't been clear.

### Language
| Signal | Choice |
|---|---|
| User says "Kotlin" or doesn't specify (default) | `kotlin` |
| User says "Java" explicitly | `java` |

### Build tool
| Signal | Choice |
|---|---|
| User says "Gradle" or doesn't specify (default) | `gradle-project-kotlin` |
| User says "Maven" explicitly | `maven-project` |
| User says "Groovy DSL" explicitly | `gradle-project` |

### Java version

| Metadata available | User specified | Action |
|---|---|---|
| yes | no | for `java` fallback to `25`; for `kotlin` fallback to `21` |
| yes | yes, in `javaVersion.values` | use user's value |
| yes | yes, **not in** `javaVersion.values` | warn the user and confirm before proceeding |
| no | no | for `java` fallback to `25`; for `kotlin` fallback to `21` |
| no | yes | trust user; note at end that version was not validated |

### Spring Boot version

| Metadata available | User specified | Action |
|---|---|---|
| yes | no | use the latest stable version extracted in Step 4 |
| yes | yes | use user's value |
| no | no | fall back to `4.0.6` |
| no | yes | trust user; note at end that version was not validated |

### Dependencies
Map the task description to starter IDs. Common mappings:

| Task / technology mentioned | Dependency IDs |
|---|---|
| REST API, web endpoints | `web` |
| Reactive / WebFlux / non-blocking | `webflux` |
| Validation (JSR-303) | `validation` |
| JPA / relational DB (ORM) | `data-jpa` |
| JDBC (no ORM) | `data-jdbc` |
| PostgreSQL | `data-jpa,postgresql` |
| MySQL | `data-jpa,mysql` |
| H2 in-memory database | `data-jpa,h2` |
| Flyway migrations | `flyway` |
| Liquibase migrations | `liquibase` |
| MongoDB | `data-mongodb` |
| Redis cache/session | `data-redis` |
| Kafka | `kafka` |
| RabbitMQ | `amqp` |
| Security / JWT / auth | `security` |
| OAuth2 resource server | `oauth2-resource-server` |
| OAuth2 client | `oauth2-client` |
| GraphQL | `graphql` |
| gRPC server | `spring-grpc-server` |
| gRPC client | `spring-grpc-client` |
| API docs / OpenAPI / Swagger | `springdoc-openapi` |
| Metrics / Prometheus scraping | `prometheus` |
| Observability / health checks | `actuator` |
| Testcontainers | `testcontainers` |
| Hot reload during development | `devtools` |
| Lombok | `lombok` |

For Kotlin projects, **do not** add `lombok` — Kotlin data classes replace it.

## Step 6 — Download and unzip

Construct the parameters from Steps 3 and 5, then download `starter.zip`.
- `baseDir`: depends on placement mode:
  - **Subproject mode**: include `baseDir` — the zip will unpack into a named subfolder.
  - **Root mode**: omit `baseDir` entirely — the zip extracts files directly at the root level, no wrapping folder.

```bash
TYPE="gradle-project-kotlin"            # or maven-project, gradle-project
LANGUAGE="kotlin"                       # or java
BOOT_VERSION="4.0.6"
JAVA_VERSION="21"
GROUP_ID="com.example"                  # from Step 3
ARTIFACT_ID="demo-service"              # from Step 3
PACKAGE_NAME="com.example"              # from Step 3 (= GROUP_ID)
DEPENDENCIES="web,actuator,validation"

curl -s "https://start.spring.io/starter.zip" \
  -d type="$TYPE" \
  -d language="$LANGUAGE" \
  -d bootVersion="$BOOT_VERSION" \
  -d baseDir="$ARTIFACT_ID" \
  -d groupId="$GROUP_ID" \
  -d artifactId="$ARTIFACT_ID" \
  -d name="$ARTIFACT_ID" \
  -d packageName="$PACKAGE_NAME" \
  -d dependencies="$DEPENDENCIES" \
  -d packaging=jar \
  -d javaVersion="$JAVA_VERSION" \
  -o "${ARTIFACT_ID}.zip"
```

The `-d baseDir=...` line is for subproject mode only — drop it in root mode.

Verify the download succeeded using shell: `file "${ARTIFACT_ID}.zip"` (the file should be a zip, not an error page).
If `file` reports it as HTML or ASCII, print the file content — the API returned an error. Fix the parameters and retry.

Both placement modes unzip the same way — the zip structure already matches the target layout:

```bash
unzip -q "${ARTIFACT_ID}.zip"
rm "${ARTIFACT_ID}.zip"
ls -la .
```

## How to run

`./gradlew bootRun` (Gradle) or `./mvnw spring-boot:run` (Maven)

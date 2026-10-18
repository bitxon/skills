# Ktor

Generator: `https://start.ktor.io` (Kotlin only)

## Step 4 — Fetch start.ktor.io metadata

Make two requests:

**Settings** — `GET https://start.ktor.io/project/settings`

Extract:
- **Latest Ktor version**: `ktor_version.default_id`
- **Latest Kotlin version**: `kotlin_version.default_id`
- **Available engines**: `engine.options[].id` (e.g. `NETTY`, `JETTY`, `CIO`, `TOMCAT`)
- **Available build systems**: `build_system.options[].id`
- **Configuration options**: `configuration_in.options[].id`

**Features** — `GET https://start.ktor.io/features/{ktorVersion}`

Each item has `xmlId` (used as the plugin ID in the generate request), `name`, `group`, and `requiredFeatures`.

If the fetches fail, proceed — Step 5 handles the fallback.

## Step 5 — Determine the tech stack

Before generating anything, infer the right choices from the task context. Ask if the user hasn't been clear.

### Build system

| Signal | Choice |
|---|---|
| User says "Gradle" or doesn't specify (default) | `GRADLE_KTS` |
| User says "Maven" explicitly | `MAVEN` |
| User says "Amper" explicitly | `AMPER` |

### Engine

| Signal | Choice |
|---|---|
| No preference specified (default) | `NETTY` |
| User says "Jetty" | `JETTY` |
| User says "CIO" or "coroutine" | `CIO` |
| User says "Tomcat" | `TOMCAT` |

### Configuration format

| Signal | Choice |
|---|---|
| No preference specified (default) | `YAML` |
| User says "HOCON" or "application.conf" | `HOCON` |
| User says "code" or "programmatic" | `CODE` |

### Ktor version

| Metadata available | User specified | Action |
|---|---|---|
| yes | no | use `ktor_version.default_id` from settings |
| yes | yes | use user's value |
| no | no | fall back to `3.4.2` |
| no | yes | trust user; note at end that version was not validated |

### Kotlin version

| Metadata available | User specified | Action |
|---|---|---|
| yes | no | use `kotlin_version.default_id` from settings |
| no | no | fall back to `2.3.20` |

### Plugins (features)

Map the task description to plugin `xmlId` values. Include required dependencies automatically (check `requiredFeatures`).

After selecting plugins from the table, verify each `xmlId` exists verbatim in the features JSON fetched in Step 4. The table is a guide for intent mapping — the fetched JSON is the source of truth for spelling. If a selected `xmlId` is not found in the fetched list, flag it to the user before proceeding.

| Task / technology mentioned | Plugin xmlId(s) |
|---|---|
| REST API / HTTP endpoints | `io.ktor/server-content-negotiation`, `io.ktor/server-kotlinx-serialization` |
| Routing only | _(routing is always included by default — no extra plugin needed)_ |
| JSON serialization | `io.ktor/server-content-negotiation`, `io.ktor/server-kotlinx-serialization` |
| Jackson serialization | `io.ktor/server-content-negotiation`, `io.ktor/server-jackson` |
| GSON serialization | `io.ktor/server-content-negotiation`, `io.ktor/server-gson` |
| Authentication (general) | `io.ktor/server-auth` |
| OAuth2 resource server — validate incoming Bearer/JWT tokens issued by an external auth server (Keycloak, Auth0, etc.) | `io.ktor/server-auth`, `io.ktor/server-auth-jwt` |
| OAuth2 client — redirect users to an external provider for login (Google, GitHub, Keycloak authorization code flow) | `io.ktor/server-auth`, `io.ktor/server-auth-oauth` |
| Basic auth | `io.ktor/server-auth`, `io.ktor/server-auth-basic` |
| Sessions / cookies | `io.ktor/server-sessions` |
| CORS | `io.ktor/server-cors` |
| CSRF protection | `io.ktor/server-csrf` |
| HTTPS redirect / HSTS | `io.ktor/server-https-redirect`, `io.ktor/server-hsts` |
| Compression / gzip | `io.ktor/server-compression` |
| Caching headers | `io.ktor/server-caching-headers` |
| Static files / content | `io.ktor/server-static-content` |
| WebSockets | `io.ktor/server-websockets` |
| Server-Sent Events | `io.ktor/server-sse` |
| Request validation | `io.ktor/server-request-validation` |
| Status pages / error handling | `io.ktor/server-status-pages` |
| Request logging / call log | `io.ktor/server-call-logging` |
| Call ID / tracing | `io.ktor/server-callid`, `io.ktor/server-call-logging` |
| Metrics / Micrometer | `io.ktor/server-metrics-micrometer` |
| OpenTelemetry | `io.opentelemetry.instrumentation/server-open-telemetry` |
| OpenAPI / Swagger UI | `io.ktor/server-openapi`, `io.ktor/server-swagger` |
| Resources (typed routes) | `io.ktor/server-resources` |
| Auto HEAD response | `io.ktor/server-auto-head-response` |
| Default headers | `io.ktor/server-default-headers` |
| Forwarded headers (proxy) | `io.ktor/server-forwarded-header-support` |
| PostgreSQL | `org.jetbrains/server-postgres` |
| MongoDB | `org.jetbrains/server-mongodb` |
| Exposed ORM | `org.jetbrains/server-exposed` |
| Kafka | `io.github.flaxoos/server-kafka` |
| RabbitMQ | `io.github.damirdenis-tudor/server-rabbitmq` |
| Dependency injection | `io.ktor/server-di` |
| Koin DI | `io.insert-koin/server-koin` |
| HTML DSL / server-side HTML (Kotlin-native) | `org.jetbrains/server-html-dsl` |
| gRPC | `org.jetbrains/kotlinx-rpc-grpc` |
| Rate limiting | `io.github.flaxoos/server-rate-limiting` |

## Step 6 — Download and unzip

The API accepts a JSON POST body. The response is a zip file with **no wrapping folder** — files unzip directly into the target directory.

Translate artifact identifiers from Step 3 to Ktor API fields:
- `artifactId` → `project_name`
- `groupId` (`com.example`) → `company_website` (reversed: `example.com`)

```bash
ARTIFACT_ID="demo-service"        # from Step 3
KTOR_VERSION="3.4.2"
KOTLIN_VERSION="2.3.20"
ENGINE="NETTY"                    # NETTY | JETTY | CIO | TOMCAT
BUILD_SYSTEM="GRADLE_KTS"         # GRADLE_KTS | MAVEN | AMPER
CONFIG_OPTION="YAML"              # YAML | HOCON | CODE
COMPANY_WEBSITE="example.com"     # groupId reversed from Step 3
# Features: comma-separated list of quoted xmlId values to include in the JSON array
FEATURES='"io.ktor/server-content-negotiation","io.ktor/server-kotlinx-serialization","io.ktor/server-cors"'

curl -s "https://start.ktor.io/project/generate" \
  -X POST \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d "{\"settings\":{\"project_name\":\"${ARTIFACT_ID}\",\"company_website\":\"${COMPANY_WEBSITE}\",\"ktor_version\":\"${KTOR_VERSION}\",\"kotlin_version\":\"${KOTLIN_VERSION}\",\"build_system\":\"${BUILD_SYSTEM}\",\"build_system_args\":null,\"engine\":\"${ENGINE}\"},\"features\":[${FEATURES}],\"configurationOption\":\"${CONFIG_OPTION}\",\"addDefaultRoutes\":true,\"addWrapper\":true}" \
  -o "${ARTIFACT_ID}.zip"
```

Verify the download succeeded: `file "${ARTIFACT_ID}.zip"` — it should report a Zip archive.
If `file` reports HTML or ASCII text, print the content — the API returned an error. Fix the parameters and retry.

The zip has **no wrapping folder**, so the extraction target must be set up beforehand.

**Root mode** — extract directly into the current directory:
```bash
unzip -q "${ARTIFACT_ID}.zip"
rm "${ARTIFACT_ID}.zip"
ls -la .
```

**Subproject mode** — create the subfolder first, then extract into it:
```bash
mkdir -p "${ARTIFACT_ID}"
unzip -q "${ARTIFACT_ID}.zip" -d "${ARTIFACT_ID}"
rm "${ARTIFACT_ID}.zip"
ls -la "${ARTIFACT_ID}"
```

## How to run

`./gradlew run` (Gradle) or `./mvnw ktor:run` (Maven)

Also report the engine and configuration format (YAML / HOCON / Code) used.

---
name: jvm-build-doctor
description: "Diagnoses and fixes Maven/Gradle build failures in JVM projects. Use when a build command fails or user reports a broken build, e.g. 'mvn clean install not working', 'gradle build failed', dependency resolution or compilation errors."
---

# JVM Build Doctor

When a user shares a build error, diagnose the likely cause and recommend a resolution path. The goal is to be **token-efficient**: identify the error category quickly, apply the most targeted lookup strategy first, and avoid wasteful requests to sites that block automated access.

> **Command convention**: prefer the wrapper (`./gradlew`, `./mvnw`) when it exists in the project. Fall back to the system installation (`gradle`, `mvn`) if the wrapper is missing or broken. All examples below use the short form — apply the wrapper prefix as appropriate.

## Error Categories

| Category | Typical signals |
|---|---|
| **Dependency resolution** | "Could not find", "Could not resolve", artifact/version missing |
| **Version conflict** | Convergence failure, "Conflict with dependency", multiple versions of same artifact |
| **Compilation error** | "cannot find symbol", "incompatible types", "method does not apply" |
| **Plugin failure** | "Execution failed for task", plugin class not found, task configuration error |
| **JVM/toolchain mismatch** | "class file has wrong version", source/target incompatibility, JAVA_HOME issues |

---

### Dependency resolution

Start with an exact lookup on Maven Central (see [Hints › Maven Central Lookups](#maven-central-lookups)) to confirm whether the artifact and version exist.

**If the artifact doesn't exist at that groupId/artifactId** — don't shotgun WebFetch calls. Do one targeted WebSearch for the groupId + artifactId together. Common causes:
- GroupId was renamed (e.g. Jackson 3: `com.fasterxml.jackson.core` → `tools.jackson.core`, except `jackson-annotations`, which keeps the old groupId)
- ArtifactId was renamed (e.g. `org.testcontainers:postgresql` → `org.testcontainers:testcontainers-postgresql`)
- Extra or missing segment in groupId
- Typo in artifactId
- Library absorbed into another artifact

**If the artifact exists but the requested version is missing** — `maven-metadata.xml` lists all published versions. Compare `<latest>`/`<release>` to what the build requested. Also check the POM of the nearest existing version for a `<relocation>` element — this signals the artifact moved to a new coordinate.

---

### Version conflict

When two dependencies pull different versions of the same artifact, build tools report convergence failures. The fix is always the same — pick a version and declare it authoritatively — but the mechanism differs:

- **Gradle**: `gradle dependencies --configuration compileClasspath` shows the full tree with `->` indicating forced resolutions. Use `resolutionStrategy.force` or a platform/BOM + `constraints` block to pin the version.
- **Maven**: `mvn dependency:tree` reveals the tree. Use `<dependencyManagement>` to declare the winning version without introducing a direct dependency.

If it's unclear which version is safe, use the Maven Central POM lookup (see [Hints › Maven Central Lookups](#maven-central-lookups)) to inspect the conflicting artifact's own dependencies and understand what introduced the pull.

---

### Compilation error

"Cannot find symbol" and "method does not apply" after a version bump almost always mean an API change — method renamed, moved to a different class, or removed entirely. Rather than guessing:

1. Identify the class/method that's missing from the error message.
2. Do a WebSearch for `<library> <version> migration` or `<class-name> removed/renamed <library>` to find the changelog or migration guide.
3. Check whether the import path changed (common in major version bumps, e.g. `javax.*` → `jakarta.*`).

If the error appears on fresh code (no recent version bump), it's more likely a missing dependency or wrong scope.

---

### Plugin failure

**Step 1 — Surface the real error**

Plugin errors often surface with a vague wrapper message that hides the actual cause. Before attempting any fix, expose the underlying error:
- Maven: `./mvnw -e` (exception traces) or `./mvnw -X` (full debug)
- Gradle: `./gradlew --info` or `./gradlew --debug`

If verbose flags don't reveal the root cause (common with external-service plugins where the real error lives inside socket traffic or a subprocess), try other approaches: force the plugin to use a known-good configuration, inspect output/log files, or reduce the problem to a minimal failing case.

**Step 2 — Search for known issues**

Search the internet for the real error string — GitHub issues, Stack Overflow, changelogs. Many plugin incompatibilities are documented with workarounds.

**Step 3 — Identify the failure type and fix**

| Failure type | What to check |
|---|---|
| Plugin vs build tool version | Build tool version vs plugin's supported matrix |
| Plugin vs Java version | Plugin changelog or GitHub releases for Java compatibility notes |
| Missing configuration | Plugin docs for required properties |
| Plugin vs external service (Docker, DB, broker) | Verify service is running. For Docker/Testcontainers: see [Hints › Docker & Testcontainers](#docker--testcontainers) — a misleading "no valid Docker environment" error usually means API version mismatch, not a connectivity problem. |

---

### JVM/toolchain mismatch

#### JVM/toolchain mismatch — Gradle

**Step 1 — Check active Java and Gradle versions**
```bash
java -version
gradle --version
```

**Step 2 — Check compatibility matrix**

| Java | Min Gradle |
|---|---|
| 17 | 7.3 |
| 21 | 8.5 |
| 25 | 9.1 |

Full matrix: https://docs.gradle.org/current/userguide/compatibility.html

> This step is critical — if Java is too new for Gradle itself, the build crashes before toolchain resolution even starts (e.g. `Unsupported class file major version`). Toolchain config cannot fix this; upgrade Gradle instead (see [Hints › Upgrade Gradle Wrapper](#upgrade-gradle-wrapper)).

**Step 3 — Check what Java version the build expects**

In `build.gradle` / `build.gradle.kts`:
- Toolchain: `java { toolchain { languageVersion = X } }` → run `gradle -q javaToolchains` to see available versions
- Effective version: `java { sourceCompatibility = X }`

**Step 4 — Analyze and fix**

| Situation | Fix |
|---|---|
| Java too new for Gradle | Upgrade Gradle wrapper (see [Hints › Upgrade Gradle Wrapper](#upgrade-gradle-wrapper)) |
| Toolchain version not found | Install the required JDK or add a toolchain resolver plugin to auto-provision |
| Wrong JDK used (no toolchain declared) | Declare a toolchain or set `JAVA_HOME` explicitly |
| Stale daemon | `gradle --stop`, then rebuild |
| Bytecode too new for runtime | Lower `sourceCompatibility`/`--release` or upgrade the runtime JVM |

---

#### JVM/toolchain mismatch — Maven

**Step 1 — Check active Java and Maven versions**
```bash
java -version
mvn --version
```

**Step 2 — Check compatibility**

Unlike Gradle, Maven doesn't perform bytecode version checks at startup — it runs on any JVM ≥ 8 and won't hard-crash on a newer Java. Skip to Step 3 unless you have a specific reason to suspect the Maven version itself.

**Step 3 — Check what Java version the build expects**

In `pom.xml`:
- Toolchain: `maven-toolchains-plugin` configuration → verify the version has an entry in `~/.m2/toolchains.xml`
- Effective version: `maven-compiler-plugin` configuration or `<properties>` (`maven.compiler.source` / `maven.compiler.release`)

**Step 4 — Analyze and fix**

| Situation | Fix |
|---|---|
| Java too new for Maven | Upgrade Maven wrapper (see [Upgrade Maven Wrapper](#upgrade-maven-wrapper)) |
| Toolchain entry missing | Add the JDK to `~/.m2/toolchains.xml` with the correct `<jdkHome>` |
| Wrong `JAVA_HOME` | `export JAVA_HOME=$(/usr/libexec/java_home -v 17)` (macOS) |
| Bytecode too new for runtime | Lower `<source>`/`<release>` in `maven-compiler-plugin` or upgrade the runtime JVM |

---

## Hints

### Shaded plugin dependencies

If the stack trace shows `*.shaded.*` package names (e.g. `org.testcontainers.shaded.com.github.dockerjava.*`), the library is bundled inside the plugin JAR with relocated packages. **Maven's `<dependencies>` in `<plugin>` config cannot override shaded dependencies** — the plugin's own JAR is higher priority in the classloader, so the replacement JAR is never reached.

Options when you hit this:
- **Upgrade the plugin itself** to a version that bundles a compatible version of the library.
- **Find workaround if upgrading is not an option** research similar issues on GitHub or Stack Overflow for a workaround.

---

### Docker & Testcontainers

**How the stack fits together**

Testcontainers bundles docker-java (sometimes shaded as `org.testcontainers.shaded.com.github.dockerjava.*`). docker-java sends HTTP requests to the Docker socket at a specific API version (e.g. `GET /v1.32/info`). Docker Engine enforces a minimum accepted API version — when the request version is too old, the daemon rejects it with HTTP 400 and returns an empty info response. This causes Testcontainers to surface a misleading `"no valid Docker environment"` or `"Could not find a valid Docker environment"` error even though Docker is running fine. The actual cause is API version mismatch, not a connectivity problem.

**Verify Docker is up and identify the active socket**

```bash
docker ps                     # confirms daemon is running and responding
docker context ls             # lists all contexts; active one marked *
ls -la /var/run/docker.sock   # macOS: verify symlink exists and where it points
```

Common macOS socket paths:
- `/var/run/docker.sock` — usually a symlink to the Docker Desktop real socket
- `~/.docker/run/docker.sock` — Docker Desktop daemon socket (`desktop-linux` context)
- `~/Library/Containers/com.docker.docker/Data/docker-cli.sock` — Docker Desktop CLI proxy (limited; returns HTTP 400 for many API calls, not a substitute for the real socket)

**Override files — read by docker-java even when shaded**

`~/.docker-java.properties`
```properties
api.version=1.44
```
Forces docker-java to negotiate API version 1.44, compatible with Docker Engine 26–29+. Effective regardless of shading.

`~/.testcontainers.properties`
```properties
docker.client.strategy=org.testcontainers.dockerclient.UnixSocketClientProviderStrategy
```
Tells Testcontainers which socket discovery strategy to use, skipping the multi-strategy fallback chain.

**General advice**

- **Search with the exact error string** — Docker/Testcontainers version incompatibilities are typically well-documented in GitHub issues and changelogs.
- **Embrace upgrades** — Docker Desktop is updated frequently and the minimum supported API version grows with Docker Engine releases. When Docker Desktop is updated and Testcontainers starts failing, upgrading Testcontainers (and docker-java along with it) is the correct long-term fix. Pinning old versions is a losing strategy.
- **When the plugin shades docker-java** (see [Shaded plugin dependencies](#shaded-plugin-dependencies)), `~/.docker-java.properties` is the only workaround short of upgrading the plugin itself.

---

### Maven Central Lookups

**Maven Central** (`repo1.maven.org`) is the source of truth for artifact metadata.
- It's accessible via `curl` with no auth, no JavaScript, and no blocking.
- `groupId` must be transformed dots → slashes (e.g. `com.fasterxml.jackson.core` → `com/fasterxml/jackson/core`)

**Lookup Endpoints:**
- Artifact and available versions - `curl -s "https://repo1.maven.org/maven2/{group/id}/{artifactId}/maven-metadata.xml"` - Returns `<latest>`, `<release>`, and full `<versions>` list.
- Inspect transitive dependencies, relocations - `curl -s "https://repo1.maven.org/maven2/{group/id}/{artifactId}/{version}/{artifactId}-{version}.pom"` - Returns all `<dependency>` entries with scopes, and any `<relocation>` block if the artifact moved.

**Sites to avoid — they will fail or mislead:**

| Site | Why |
|---|---|
| `mvnrepository.com` | Cloudflare blocks all automated access (HTTP 403) |
| `search.maven.org` Solr API | Stale index — has returned wrong latest versions |
| `central.sonatype.com` REST endpoints | Return 404 or require JavaScript rendering |

### Upgrade Gradle Wrapper

**Never edit `gradle-wrapper.properties` manually** — `distributionUrl` and the `gradle-wrapper.jar` binary must stay in sync; only the wrapper task updates both.

```bash
./gradlew wrapper --gradle-version 8.1.1    # Upgrade to a specific version
./gradlew wrapper --gradle-version latest   # Upgrade to latest (resolves at execution time)

# If ./gradlew itself is broken, use the system Gradle installation
gradle wrapper --gradle-version 8.1.1
gradle wrapper --gradle-version latest
```

### Upgrade Maven Wrapper

**Never edit `.mvn/wrapper/maven-wrapper.properties` manually** — `distributionUrl` and the `maven-wrapper.jar` binary must stay in sync; only the wrapper plugin updates both.

```bash
./mvnw wrapper:wrapper -Dmaven=3.9.6  # Upgrade to a specific version (system Maven)
mvn wrapper:wrapper -Dmaven=3.9.6     # If ./mvnw itself is broken, use the system Maven installation

```

Maven wrapper has no `latest` shortcut — check the current release at https://maven.apache.org/download.cgi and specify the version explicitly.

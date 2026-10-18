---
name: jvm-scaffold
description: "Scaffolds a new Java/Kotlin backend project with Spring Boot (default), Quarkus, or Ktor. Use when user wants to create, bootstrap, or start a JVM service, microservice, or REST API. Not for Dropwizard, Helidon, or Micronaut."
---

# JVM Scaffold

This skill creates a working Spring Boot, Quarkus, or Ktor project using the framework's official generator API, unzips it, and verifies the build compiles cleanly.

Shared steps live in this file. Framework-specific steps (metadata, tech stack, download, unzip) live in `references/`.

## Step 1 — Determine the framework

Pick the framework from user intent, then **read the matching reference file** before continuing. Ask if the user hasn't been clear.

| Signal | Framework | Reference |
|---|---|---|
| "Spring", "Spring Boot", or no framework specified (default) | Spring Boot | [references/spring.md](references/spring.md) |
| "Quarkus" | Quarkus | [references/quarkus.md](references/quarkus.md) |
| "Ktor" | Ktor | [references/ktor.md](references/ktor.md) |
| "Dropwizard", "Helidon", "Micronaut" | not supported | tell the user and stop |

## Step 2 — Determine the placement mode

Decide where the project files should land **before** doing anything else. Ask if the user hasn't been clear.

| Signal | Mode | Description |
|---|---|---|
| "in the current folder", "here", "in this directory", "as root project", or no placement cue | **root** (default) | files go directly into the current working directory |
| "as a module", "in a subfolder", "as a subproject" | **subproject** | files go into a new subfolder named after the artifactId |

Before proceeding, check if the target directory already contains a project (look for `build.gradle.kts`, `build.gradle`, `pom.xml`, `gradlew`, or `mvnw`). If found, warn the user and ask for confirmation before continuing.

## Step 3 — Determine artifact identifiers

- **artifactId** — project / service name, lowercase-hyphenated (`demo-service`).
  Derive from task context. If not determinable, ask the user.
- **groupId** — company domain in reverse notation (`com.example`).
  Derive only from what the user explicitly stated in the prompt (e.g. "use com.acme", "for Acme Corp", "domain is acme.com"). Do **not** infer from email addresses, session info, git config, or any other implicit source. If not explicitly provided, ask the user.

`packageName` = `groupId` (reversed domain only, nothing appended).

## Steps 4–6 — Framework-specific

Follow the reference file selected in Step 1:
- **Step 4** — Fetch generator metadata
- **Step 5** — Determine the tech stack
- **Step 6** — Download and unzip

## Step 7 — Build and verify

**Subproject mode** — use a subshell so the working directory is not changed for subsequent commands:
- Gradle: `(cd "${ARTIFACT_ID}" && chmod +x gradlew && ./gradlew build --no-daemon -x test 2>&1 | tail -30)`
- Maven: `(cd "${ARTIFACT_ID}" && chmod +x mvnw && ./mvnw verify -DskipTests --no-transfer-progress 2>&1 | tail -30)`

**Root mode** — run directly from the current directory:
- Gradle: `chmod +x gradlew && ./gradlew build --no-daemon -x test 2>&1 | tail -30`
- Maven: `chmod +x mvnw && ./mvnw verify -DskipTests --no-transfer-progress 2>&1 | tail -30`

A successful build ends with `BUILD SUCCESSFUL` (Gradle) or `BUILD SUCCESS` (Maven). If the build fails, diagnose from the output.

## Step 8 — Tell the user what was created

After a clean build, report in short form:
- Project location (absolute path)
- Framework, language, framework version, build tool, and Java/Kotlin version used
- Dependencies / extensions / plugins included
- groupId, artifactId, and package used
- How to run (see the reference file)
- If generator metadata was unavailable and the user provided versions, note that those were used as-is without validation.

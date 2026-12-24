# Skills

A collection of AI agent skills for software development.

## Install

Claude Code (from GitHub):

```
/plugin marketplace add bitxon/skills
/plugin install all-skills@bitxon
```

Claude Code (from a local clone; edits are picked up in new sessions):

```
/plugin marketplace add ~/path/to/skills
/plugin install all-skills@bitxon
```

Skills are namespaced, e.g. `all-skills:jvm-scaffold`.

## Skills

- **[jvm-build-doctor](skills/jvm-build-doctor/SKILL.md)** — Diagnoses and resolves Maven and Gradle build failures: dependency resolution, version conflicts, compilation errors, plugin failures, and JVM/toolchain mismatches
- **[jvm-scaffold](skills/jvm-scaffold/SKILL.md)** — Scaffolds a new Spring Boot, Quarkus, or Ktor microservice or REST API project via the framework's official generator
- **[rest-api-design](skills/rest-api-design/SKILL.md)** — REST API design standards: endpoint naming, HTTP methods, status codes, pagination, error responses, versioning

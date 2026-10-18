# AI Agents Kit

A catalog of skills, agents, and related AI building blocks.

## Install

Claude Code (from GitHub):

```
/plugin marketplace add bitxon/ai-agents-kit
/plugin install ai-agents-kit@ai-agents-kit
```

Claude Code (from a local clone; edits are picked up in new sessions):

```
/plugin marketplace add ~/path/to/ai-agents-kit
/plugin install ai-agents-kit@ai-agents-kit
```

Skills are namespaced, e.g. `ai-agents-kit:jvm-scaffold`.

## Skills

- **[jvm-build-doctor](skills/jvm-build-doctor/SKILL.md)** — Diagnoses and resolves Maven and Gradle build failures: dependency resolution, version conflicts, compilation errors, plugin failures, and JVM/toolchain mismatches
- **[jvm-scaffold](skills/jvm-scaffold/SKILL.md)** — Scaffolds a new Spring Boot, Quarkus, or Ktor microservice or REST API project via the framework's official generator
- **[rest-api-design](skills/rest-api-design/SKILL.md)** — REST API design standards: endpoint naming, HTTP methods, status codes, pagination, error responses, versioning

## Agents

TBD

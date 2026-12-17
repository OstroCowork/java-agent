# Changelog

All notable changes to `java-agent` (**Java Agent**) are documented in this file.

## 1.0.0

- Initial baseline release of **Java Agent** (`java-agent`).
- Configured **General Java & JVM Developer** persona (`PROMPT.md`) for Java 21+ applications, Spring Boot/Quarkus microservices, Maven/Gradle builds, and JUnit 5 test suites.
- Set execution profile to `write` mode (`coding` model tier, `auto` policy) with `code_patch` handoff contract and static skill `root-cause-debugger`.
- Enforced Layer-A file access policy restricting writes to `**/*.java`, `**/pom.xml`, `**/*.gradle`, `**/*.gradle.kts`, `src/main/resources/**`, and `src/test/**` while blocking DevOps/IaC paths.

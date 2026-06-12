# Java & Spring Boot Senior Engineer Skill

<p align="center">
  <img src="https://img.shields.io/badge/version-3.0.0-blue?style=for-the-badge" alt="Version 3.0.0">
  <img src="https://img.shields.io/badge/Spring_Boot-4.0.6-green?style=for-the-badge&logo=spring&logoColor=white" alt="Spring Boot 4.0.6">
  <img src="https://img.shields.io/badge/Java-17--25_LTS-orange?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 17-25">
  <img src="https://img.shields.io/badge/license-MIT-green?style=for-the-badge" alt="MIT License">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Parts-14-purple?style=flat-square" alt="14 Parts">
  <img src="https://img.shields.io/badge/Lines-2100%2B-blue?style=flat-square" alt="2100+ lines">
  <img src="https://img.shields.io/badge/Verified-Spring%20Boot%20Docs-success?style=flat-square" alt="Verified against docs">
  <img src="https://img.shields.io/badge/model-Claude%20Sonnet%204.6-6A5ACD?style=flat-square" alt="Claude Sonnet 4.6">
</p>

An AI skill that turns Claude into a senior (10+ year) Java & Spring Boot engineer — for code review, architecture design, security audits, performance tuning, and production deployment guidance. Built for **Claude Code** and **Cowork**, verified line-by-line against the [official Spring Boot 4.0.6 documentation](https://docs.spring.io/spring-boot/index.html).

---

## Why this skill exists

General-purpose models are trained on a mix of Spring Boot 2.x, 3.x, and 4.x material, plus years of Stack Overflow answers describing patterns that are now **deprecated or retired**. Left unguided, Claude will confidently:

- Recommend `RestTemplate` (maintenance mode) instead of `RestClient` / `@HttpExchange`
- Suggest Netflix `Hystrix`, `Ribbon`, or `Zuul` (all retired from Spring Cloud)
- Use `Spring Cloud Sleuth` for tracing (replaced by Micrometer Tracing since 2022.0)
- Mix `javax.persistence` and `jakarta.persistence` imports
- Hardcode `-Xmx` JVM flags instead of container-aware `-XX:MaxRAMPercentage`
- Use `@MockBean` (deprecated since Boot 3.4) instead of `@MockitoBean`

This skill gives Claude an explicit, version-pinned baseline plus 14 parts of senior-engineer playbooks so it stops guessing and starts citing the current correct pattern.

---

## What's inside

| Part | Topic |
|------|-------|
| Version Baseline | Spring Boot 4.x vs 3.x LTS component matrix — read first |
| I | Modern Java (8–25+), JVM internals, concurrency, collections internals (HashMap, etc.) |
| II | Spring Boot 4 architecture, Lombok, MapStruct, Bean Validation, Spring Security, Spring Cloud |
| III | Data layer — MyBatis, JPA/Hibernate, Flyway, SQL tuning, Redisson distributed locking |
| IV | Code quality checklist (field injection, transactional gotchas, N+1 queries, etc.) |
| V | REST API design |
| VI | Security audit (OWASP-aligned) |
| VII | Testing — JUnit 5, Mockito/`@MockitoBean`, Testcontainers, ArchUnit |
| VIII | Performance — JVM tuning, container-aware flags, profiling |
| IX | Architecture blueprints — RBAC permission systems |
| X | Production checklists — Kubernetes probes, structured logging |
| XI | Quick reference / annotations cheat sheet |
| XII | GraalVM Native Image & AOT processing |
| XIII | Kafka messaging patterns |
| XIV | Spring AI (`ChatClient.Builder`, streaming) |
| Appendix A | Interview reference (Java/Spring fundamentals) |
| Appendix B | Version compatibility matrix |

## Version baseline (verified against docs.spring.io)

| Component | Spring Boot 4.x (latest) | Spring Boot 3.x (LTS) |
|---|---|---|
| Spring Boot | **4.0.6** | 3.5.x |
| Spring Framework | **7.0.x** | 6.x |
| Java minimum | **17** (Java 21 = primary production LTS) | 17 |
| Servlet / Tomcat | **6.1 / 11.0.x** | 6.0 / 10.1.x |
| Spring Security | **7.x** | 6.x |
| Hibernate | **7.x** | 6.x |
| JPA namespace | `jakarta.persistence` only | `jakarta.persistence` only |
| GraalVM | **25** (Native Build Tools 0.11.5) | 22+ |

> `javax.persistence` is gone since Boot 3.0 · Sleuth → Micrometer Tracing · Hystrix/Ribbon/Zuul → Resilience4j/Spring Cloud LoadBalancer/Gateway · `@MockBean` → `@MockitoBean` (Boot 3.4+)

---

## Benchmark results

Benchmarked with the [Claude skill-creator](https://github.com/anthropics/skills) eval harness on **Claude Sonnet 4.6**: 3 realistic prompts, each run **with** and **without** the skill loaded, single executor run per configuration.

| Eval | With skill | Without skill | Gap closed by skill |
|---|---|---|---|
| **1. PR code review** (field injection, N+1 query, `@Transactional` on private method, `findById` returning raw entity) | 6/6 (100%) | 6/6 (100%) | — both pass; core review skills are within base-model competence |
| **2. HashMap key bug** (missing `hashCode`, equals/hashCode contract, mutable map keys) | 5/5 (100%) | 5/5 (100%) | — both pass; collections internals are well-known |
| **3. New microservice architecture** (JWT, inter-service calls, circuit breaker, tracing, Kubernetes, container JVM tuning) | **7/7 (100%)** | 6/7 (85.7%) | **Container-aware JVM flags** (`-XX:MaxRAMPercentage`) — without the skill, the model recommends a hardcoded `-Xmx`, a real production misconfiguration on Kubernetes |

### Aggregate

| Metric | With skill | Without skill | Delta |
|---|---|---|---|
| Pass rate (mean) | **1.000** | 0.952 | +0.048 |
| Time per query (mean) | 180.7s | 140.4s | +40.3s |
| Tokens per query (mean) | 51,358 | 21,487 | +29,871 |

**Takeaways:**

- The skill's measured value is concentrated in **deployment-era correctness** — container/Kubernetes JVM tuning, current vs. deprecated Spring Cloud components (Resilience4j not Hystrix, Micrometer not Sleuth, `RestClient`/`@HttpExchange` not `RestTemplate`), and `jakarta.*` namespace discipline.
- For well-known fundamentals (code review heuristics, `HashMap` internals), Claude Sonnet 4.6 already scores 100% unaided — the skill's role there is to make those answers **consistent and citation-grounded** rather than to fix failures.
- The skill costs roughly **+30k tokens and +40s** per query in exchange for guaranteed avoidance of retired APIs and a complete, version-correct production checklist — a worthwhile trade for architecture and deployment work, optional for quick syntax questions.

Full benchmark data: [`benchmarks/iteration-1/benchmark.json`](benchmarks/iteration-1/benchmark.json) · Eval definitions: [`evals/evals.json`](evals/evals.json)

---

## Installation

### Claude Code (project or global)

```bash
# Project-level (this repo / your project only)
mkdir -p .claude/skills/java-springboot
cp java_springboot.skill.md .claude/skills/java-springboot/SKILL.md

# Global (all projects)
mkdir -p ~/.claude/skills/java-springboot
cp java_springboot.skill.md ~/.claude/skills/java-springboot/SKILL.md
```

Restart Claude Code if `~/.claude/skills/` did not exist before — new top-level skill directories require a restart to be watched.

### Cowork

```powershell
# Windows PowerShell — copy into Cowork's skills directory
$coworkSkills = "$env:APPDATA\Claude\local-agent-mode-sessions\skills-plugin\<machine-id>\<session-id>\skills\java-springboot"
New-Item -ItemType Directory -Force $coworkSkills
Copy-Item "java_springboot.skill.md" "$coworkSkills\SKILL.md"
```

Then restart Cowork. The skill will appear in `/skills` as `java-springboot`.

---

## Usage

The skill auto-activates on relevant requests in Claude Code / Cowork. Just ask naturally:

```
Review this Java/Spring Boot class for issues

Why is this Spring Boot endpoint slow?

Design a permission/RBAC system for a multi-tenant app

Help me set up a new Spring Boot 4 microservice with JWT, circuit breakers, and Kubernetes deployment

Explain how HashMap works and why my lookups are failing

Run a security audit on this Spring Security config
```

### Quick triggers

| User says… | Skill section used |
|---|---|
| "review this code" | Part IV — Code Quality Checklist |
| "why is this slow" | Part VIII — Performance |
| "security audit" | Part VI — Security Audit |
| "explain how HashMap works" | Part I — Collections Internals |
| "design a permission system" | Part IX — Architecture Blueprints |
| "help me with multithreading" | Part I — Concurrency |
| "Spring Cloud setup" | Part II — Spring Cloud |
| "write tests" | Part VII — Testing Strategy |
| "GraalVM / native image" | Part XII — GraalVM & AOT |
| "Kafka" | Part XIII — Messaging |

---

## Repository structure

```
java-springboot-skill/
├── java_springboot.skill.md   # The skill itself (SKILL.md content)
├── skill.json                 # Package metadata
├── evals/
│   └── evals.json             # 3 realistic evaluation prompts
├── benchmarks/
│   └── iteration-1/
│       ├── benchmark.json     # With/without-skill comparison data
│       └── eval-review.html   # Static review viewer
├── CLAUDE.md                  # Maintainer guidance
├── LICENSE
└── README.md
```

---

## Contributing

Issues and PRs welcome — especially:

- New Spring Boot 4.x / Spring Framework 7.x breaking changes as they're released
- Additional architecture blueprints (event-driven, multi-tenancy, CQRS)
- Harder evals that probe skill-dependent knowledge gaps

See [CLAUDE.md](CLAUDE.md) for maintainer notes on keeping the version baseline current.

## License

[MIT](LICENSE)

# CLAUDE.md

This file provides guidance to Claude (Claude Code / Cowork) when working with this repository.

## Project Overview

This repo packages a single Claude skill — `java-springboot` — that turns Claude into a senior
Java & Spring Boot engineer. The skill is one Markdown file (`java_springboot.skill.md`) with
YAML frontmatter, organized into 14 parts plus appendices. There is no build step; the skill
content IS the product.

## Repository Structure

```
java_springboot.skill.md   # Source of truth — the skill content (frontmatter + 14 parts + appendices)
skill.json                 # Package metadata (name, version, keywords, install instructions)
evals/evals.json           # Eval prompts used to benchmark the skill (skill-creator schema)
benchmarks/iteration-1/     # Benchmark results: with_skill vs without_skill runs
CLAUDE.md                   # This file
README.md                   # User-facing docs, benchmark summary, install instructions
LICENSE                      # MIT
```

## Editing the Skill

`java_springboot.skill.md` frontmatter fields (Claude Code skill format):

- `name` — must match the directory name when installed (`java-springboot`)
- `description` — what the skill covers; shown to Claude for auto-activation matching
- `when_to_use` — trigger phrases; keep in sync with the "Quick Triggers" table in the body
- `model` — target model (currently `claude-sonnet-4-6`)

When updating content:

1. **Version Baseline table is the source of truth** — if Spring Boot, Spring Framework,
   Hibernate, Servlet/Tomcat, Spring Security, or GraalVM versions change, update this table
   FIRST, then check every part of the skill for stale version references.
2. **Deprecation notes must stay current.** Known retired/deprecated items tracked in this
   skill: Spring Cloud Sleuth (→ Micrometer Tracing), Netflix Hystrix/Ribbon/Zuul (→ Resilience4j /
   Spring Cloud LoadBalancer / Spring Cloud Gateway), `RestTemplate` (maintenance, prefer
   `RestClient`/`@HttpExchange`), `@MockBean` (→ `@MockitoBean` since Boot 3.4), `javax.persistence`
   (→ `jakarta.persistence` since Boot 3.0).
3. **Verify against official docs** before merging version bumps:
   https://docs.spring.io/spring-boot/index.html (and the corresponding Spring Framework,
   Spring Security, and Spring Cloud release notes).
4. Bump `version` in the frontmatter header and in `skill.json` together, following semver:
   - patch — wording/clarity fixes, no factual changes
   - minor — new sections, new patterns added
   - major — version baseline bump (e.g. Spring Boot 4 → 5) or structural rewrite

## Running Evals / Benchmarks

This skill was benchmarked using the `skill-creator` workflow (evals → with/without-skill
subagent runs → grading → `benchmark.json` → static HTML viewer). To re-run after a content
change:

1. Update `evals/evals.json` if the change affects existing expectations, or add new evals for
   newly-added content.
2. Spawn paired subagents (one with the skill installed at
   `.claude/skills/java-springboot/SKILL.md`, one without) for each eval prompt.
3. Grade each run's output against `evals[].expectations[]`.
4. Write results to `benchmarks/<iteration>/benchmark.json` following the skill-creator
   `benchmark.json` schema (see `references/schemas.md` in the skill-creator skill) —
   field names (`configuration`, `result.pass_rate`, etc.) must match exactly or the
   viewer renders empty values.

## Style Guidelines for Skill Content

- Tables over prose for version matrices and quick-reference material.
- Every code example should be copy-pasteable and use `jakarta.*` imports, not `javax.*`.
- Flag deprecated patterns inline with `⚠️` or a "NOT X, use Y" note rather than omitting them —
  engineers will still encounter them in legacy code and need to recognize + migrate them.
- Keep the "Quick Triggers" table in sync with actual section headers; it's the routing table
  Claude uses to find the right part of the skill quickly.

## Git Workflow

Never push directly to `main`. Always:

1. Create a branch: `git checkout -b feat/...` or `fix/...`
2. Commit changes
3. Push branch: `git push -u origin <branch>`
4. Open a PR for review — version baseline changes should be reviewed against the cited
   Spring Boot docs link.

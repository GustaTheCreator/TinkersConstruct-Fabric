# AGENTS.md
## Project
Unofficial Fabric port of Tinkers' Construct 3 for Minecraft 1.21.1, built from the NeoForge port `vancevoj/neotinkers`. Sibling repo `../Mantle` holds the required library.

## Commands
Gradle must run on **JDK 25** (Loom 1.19 requires it); code compiles with `--release 21`.
- Install: none (Gradle wrapper)
- Run: `./gradlew runClient` / `./gradlew runServer`; verify the game process uses Java 21
- Test: `./gradlew build` (must pass before a task is done)
- Remaining work: `./gradlew compileJava -PfullSources` (expected to fail until the port is complete; record the error count in CONTEXT.md)

## Conventions
- Java, Mojang mappings + Parchment. Never Yarn.
- Keep mod ids `tconstruct` / `mantle`, packages `slimeknights.*`, registry names and data paths.
- One source set (common and client together), as upstream.
- Follow upstream formatting (`.editorconfig`). Keep diffs against `neotinkers` small: replace loader glue, do not refactor.
- Fluid amounts are Tinkers mB; convert ×81 only at the Fabric Transfer API boundary, see docs/decisions.md.
- Versions live in `gradle.properties`.

## Boundaries
- Never: commit secrets, edit `src/generated` by hand, add dependencies without asking.
- Never push, fork or publish without the user's approval. `origin` is the public GitHub repo; upstream push URLs are `DISABLED`.
- Do not copy GPL code (for example `Sukvii/TinkersConstruct-1.21.1`).
- Keep `LICENSE` and `assets/tconstruct/sounds/_credits.txt`.

## Pointers
PRD.md (what/why) · ARCHITECTURE.md (how) · DESIGN_SYSTEM.md (UI) · CONTEXT.md (state) · docs/decisions.md (why we chose) · docs/porting-plan.md (phases)

Project skills (`.agents/skills/`): `tic-neoforge-mapping`, `tic-mixins`, `tic-build`, `tic-verify`.

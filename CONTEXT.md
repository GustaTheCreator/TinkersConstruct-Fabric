# Context
Updated: 2026-12-03

## Goal now
Port Mantle to Fabric (phase 1 in docs/porting-plan.md).

## Status (done / in progress / blocked)
- Done: both repos cloned with history, branch `fabric/1.21.1`, remotes set, push disabled.
- Done (phase 0): Fabric Loom skeleton; `./gradlew build` passes in both repos.
- Done: Mantle baseline `./gradlew compileJava -PfullSources` = 932 errors in about 168 of 603 files (2026-12-03). 383 are missing `net.neoforged` packages; most of the rest are the symbols those provided.
- Not done: no game code ported; `runClient`/`runServer` never run.
- Code graphs (AST only) in `graphify-out/` of both repos, git-ignored; refresh with `graphify update .`.

## Next steps
1. Phase 1, step 1: registries (docs/porting-plan.md).

## Open questions
- Publish to GitHub (fork or new repo)? Needs approval.
- Fluid units, decide before phase 3. (a) Droplets everywhere (proposed): native Fabric amounts, every fluid amount in data JSON and datagen changes. (b) mB inside, ×81 only at the Transfer API boundary: data files untouched, amounts that are not multiples of 81 droplets need rounding rules.

## Gotchas (non-obvious things a new session must know)
- Without `-PfullSources` only `src/fabric` is built: a green build says nothing about ported code.
- Porting Lib 1.21.1 exists only on `https://mvn.devos.one/snapshots`; `client_events` pulls `com.github.Chocohead:Fabric-ASM` from jitpack.
- `Mantle/net/neoforged/.../AttachmentType.java` at the Mantle repo root is a tracked upstream file outside the source sets.
- Upstream history of `neotinkers`/`neomantle` is rewritten (merge base with SlimeKnights is from 2018): upstream updates arrive by pulling from `neotinkers`, not from `slimeknights`.
- Official SlimeKnights Mantle has a NeoForge `1.21` branch and an official 1.21 Tinkers' port is announced for NeoForge. It is not the base here.
- Gradle on JDK 25 may also launch the game on 25; no Java 21 toolchain is configured yet.

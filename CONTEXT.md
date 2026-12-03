# Context
Updated: 2026-12-03

## Goal now
Port Mantle to Fabric (phase 1 in docs/porting-plan.md).

## Status (done / in progress / blocked)
- Done: both repos cloned with history, branch `fabric/1.21.1`, public `origin` on GitHub, upstream push disabled.
- Done (phase 0): Fabric Loom skeleton; `./gradlew build` passes in both repos.
- Done (phase 1a implementation): Fabric registers Mantle's existing `mantle:resource_or_tag_key` argument. The remapped JAR includes the argument and its serializer as Java 21 classes.
- Verified: both default builds pass. Mantle's Java 21 headless GameTest passed for registry lookup, resource and tag parsing, invalid input, and command packet encoding/decoding. A bundled Porting Lib self-test failed separately.
- Done (phase 1a runtime gate, 2026-12-03): Java 21 dedicated server (loader 0.20.1, Fabric API 0.116.18, Mantle jar, temporary test-command mod) reached `Done` with `mantle:resource_or_tag_key` registered. A client in a temporary Prism instance (Mantle, Fabric API, mcpfabric 1.1.0; no test mod) joined and ran the test commands: resource ID and `#` tag parsed correctly, invalid input was rejected, no client errors. The server logged one `No key layers in MapLike[{}]` error at startup (judged to come from the test server's flat-world settings). Temporary instance and server were deleted afterwards. Evidence: `../evidence/phase-1a-2026-12-03/`; test-driving notes are in the Obsidian note `Mod debugging tools`.
- Done (phase 1b, 2026-12-03): block, block item, block entity, entity, enum, attribute, effect and potion register wrappers and their holder objects, plus signs, burnable items, spawn eggs and log stripping. Menu, argument type and fluid wrappers are not ported.
- Verified (phase 1b): both default builds pass. A dev-only consumer mod on a Java 21 dedicated server passed 25/25 checks on a saved world (24/24 on a fresh one). A temporary Prism client joined, received the test sign chunks and rendered the test mob; no crash. Not tested: sign editing and rendering, block models (assets are not packaged yet), item use by the player. Evidence: `../evidence/phase-1b-2026-12-03/`.
- Done (phase 1c, 2026-12-03): `mantle:smelting`, `blasting`, `smoking`, `campfire`, both shaped crafting serializers, the three Mantle conditions, Mantle loot registrations (not `set_fluid`) and the `mantle:potion` ingredient.
- Verified (phase 1c): both default builds pass. Java 21 dedicated server plus temporary Prism client: smelting 33/33 at startup and after `/reload`; conditions 10/10 with the tag filled, emptied and refilled across `/reload`; potion ingredient 28/28 at startup, including packet and JSON codec round trips, and the joined client received it as `PotionIngredient`. On the final jar (server only) the potion ingredient passed 29/29 before and after a `/reload` that changed its item tag, with smelting 33/33 and conditions 10/10 after the reload. Temporary instance and server were deleted. Evidence: `../evidence/phase-1c-2026-12-03/`.
- Mantle baseline: `./gradlew compileJava -PfullSources` reports 778 errors after phase 1c (886 after 1b, 932 before). Tinkers full-source compile reports 23220 errors; Tinkers gameplay code is still unported.
- Code graphs (AST only) in `graphify-out/` of both repos, git-ignored; refresh with `graphify update .`.

## Next steps
1. Phase 1d: fluids and networking (Phase 1 implementation sequence in docs/porting-plan.md), then `set_fluid` and the fluid ingredient.
2. Transform NeoForge data keys at the packaging boundary before bundling Tinkers data (see Datapack compatibility in docs/porting-plan.md).
3. `MenuTypeDeferredRegister` with the first real menu caller.

## Gotchas (non-obvious things a new session must know)
- The default Mantle build compiles a subset of upstream classes selected in `build.gradle`. The default Tinkers build still compiles only `src/fabric`.
- Fabric Loader silently skips a bundled mod with an unmet dependency, and the dev classpath hides it. After changing `port_lib_modules`, boot the remapped jar outside the dev environment and check the mod list.
- Every recipe skipped by a false condition logs `ERROR Parsing error loading recipe` (Porting Lib behaviour) on each load; Tinkers data will make this noisy.
- `neoforge:conditions` and NeoForge custom ingredient `type` keys fail silently on Fabric: the recipe loads unguarded or accepts too much.
- Mantle signs have no client renderer until phase 1e, so they are invisible in game.
- Porting Lib 1.21.1 exists only on `https://mvn.devos.one/snapshots`; `client_events` pulls `com.github.Chocohead:Fabric-ASM` from jitpack.
- `Mantle/net/neoforged/.../AttachmentType.java` at the Mantle repo root is a tracked upstream file outside the source sets.
- Upstream history of `neotinkers`/`neomantle` is rewritten (merge base with SlimeKnights is from 2018): upstream updates arrive by pulling from `neotinkers`, not from `slimeknights`.
- Official SlimeKnights Mantle has a NeoForge `1.21` branch and an official 1.21 Tinkers' port is announced for NeoForge. It is not the base here.
- Gradle on JDK 25 may also launch the game on 25; no Java 21 toolchain is configured yet.

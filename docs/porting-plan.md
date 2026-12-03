# Porting plan: NeoForge 1.21.1 → Fabric 1.21.1

API replacements: `.agents/skills/tic-neoforge-mapping/SKILL.md`.

## Size (measured 2026-12-03)
- Tinkers: 1963 Java files, about 198k lines; 550 import `net.neoforged` (212 classes). Files touching: fluids 230, data components 76, client 63, events 52, datagen 46, capabilities 37, network 31, registries 30, item abilities 30, item handlers 27, model loaders 7.
- Mantle: 603 Java files. Baseline 932 errors. Missing `net.neoforged` packages by occurrences: `common`, `fluids`, `client.model` largest.
- Access transformers: 213 lines (Tinkers) + 113 (Mantle) to convert to access wideners.

## Hard parts, highest risk first
1. **Fluids and transfer.** Porting Lib has `FluidStack`, `FluidType`, `FluidIngredient`, `FluidTank`, but transfer is Fabric `Storage<FluidVariant>`: no `IFluidHandler`/`FluidAction`. Internal amounts stay mB; the boundary converts ×81 to `long` droplets and moves whole mB only. About 64 files use `FluidAction`; amounts also appear in recipes, datagen, GUIs and config.
2. **Item and block extension methods** (Tinkers override counts):

| Method | Count | Replacement |
|---|---|---|
| `canPerformAction` | 52 | Porting Lib `ItemAbilityItem` |
| `getMaxDamage` | 11 | check: data component or mixin |
| `getEnchantmentLevel` | 11 | mixin |
| `getAttributeModifiers` | 11 | check Fabric item API / mixin |
| `initializeClient` | 10 | Porting Lib `ClientExtensionsRegistry`; fluids use `FluidRenderHandlerRegistry` |
| `getToolModifiedState` | 5 | Porting Lib `item_abilities` events |
| `getBurnTime` | 5 | Porting Lib `CustomFuelItem` |
| `elytraFlightTick` / `canElytraFly` | 5 / 1 | Fabric `FabricElytraItem`, `EntityElytraEvents` |
| `shouldCauseReequipAnimation` | 4 | Porting Lib `ReequipAnimationItem` |
| `onLeftClickEntity` | 4 | Fabric `AttackEntityCallback` or mixin |
| `damageItem` | 4 | Porting Lib `CustomDamageItem` |
| `makesPiglinsNeutral` | 3 | Porting Lib `PiglinsNeutralItem` |
| `isCorrectToolForDrops` | 2 | vanilla method, check signature |
| `onBlockStartBreak` | 1 | Fabric `PlayerBlockBreakEvents` or mixin |
| `getFriction` | 1 | Porting Lib `CustomFrictionBlock` |
| `canWalkOnPowderedSnow` | 1 | Porting Lib `WalkOnSnowItem` |
| `canSustainPlant` | 1 | mixin |

3. **Client rendering and models.** Geometry loaders and `ModelData` exist in Porting Lib; quad pipeline differs (Fabric Renderer API; check Sodium).
4. **Events.** `@SubscribeEvent` handlers become callbacks; priorities and cancellation need review one by one.

## Phases
Each phase ends with `./gradlew build` green and an updated error count in CONTEXT.md.

| Phase | Content | Exit check |
|---|---|---|
| 0 ✔ | Loom skeleton, dependencies resolve, Mantle baseline | `./gradlew build` |
| 1 | Mantle: registries → conditions/ingredients/codecs → networking → fluids/transfer → events → client → datagen → access widener | `compileJava -PfullSources` 0 errors; client and server boot |
| 2 | Tinkers builds against local Mantle (`maven-publish` to mavenLocal; Loom composite builds not verified). Registries, `library` data core | error count falling; datapack loads |
| 3 | `fluids`, `smeltery` | GameTest: melt and cast |
| 4 | `tools`, modifiers, item hooks and mixins | GameTest: assemble, damage, repair |
| 5 | `tables`, `common`, `shared`, `world`, `gadgets` | world generates, stations work |
| 6 | Client: models, renderers, screens, books | screenshot pass, no missing models |
| 7 | JEI/EMI, other integrations, datagen | recipes visible |
| 8 | Verification, balance, README, release (needs approval) | PRD requirements |

### Phase 1 implementation sequence

Keep existing Java files in `src/main/java`. Use a small, explicit include list in Mantle's existing `main` source set for the runnable slice. Grow it with each dependency group and remove the temporary filter once all sources compile. Keep `-PfullSources` as a diagnostic during the transition. Compare the first failing files with `mantle-baseline.log` (932 errors on 2026-12-03); a lower count alone is not a pass.

| Step | Scope | Pass condition |
|---|---|---|
| 1a | Make `MantleFabric` register the existing `ResourceOrTagKeyArgument.Info` using Fabric `ArgumentTypeRegistry`. Keep `mantle:resource_or_tag_key` and both resource and tag parsing. This class uses vanilla and Brigadier APIs, which keeps the initial slice independent of the recipe and fluid code. | `build` includes the argument class. A JDK 21 dedicated server reaches `Done`, the command argument registry contains that ID, and a client can join and exercise a command using it. Use a test command if Mantle's command tree is still excluded. |
| 1b | Port the Mantle wrappers used by `TinkerModule` (`registration/deferred/` and the matching holder objects). Keep the existing factories and lazy holder contracts. Start with blocks before block items, then block entities, entities and menus. Defer fluid-specific registration to 1d. | A real upstream registration path or a dev-only consumer fixture exercises a holder and a dependent factory. Check bind timing and exact IDs before adding more wrappers. |
| 1c | Port `MantleConditions`, `MantleIngredients`, `MantleRecipes` and the codec/loadable code they call. Start with `mantle:smelting` using vanilla items. Add one Mantle tag condition and one custom ingredient next. | Load recipes at startup and after `/reload`. Check a true and false condition, including a false condition guarding a missing optional entry. Verify a client can join and the custom ingredient round-trips through its packet codec. |
| 1d | Port predicates, fluid transfer loaders and container interaction. Port config, networking, lifecycle callbacks and the remaining commands as their callers enter the slice. Add only the access widener or mixin each slice needs when it needs it. | Mantle's container transfers handle complete, partial and rejected transfers. Check packet handling on the correct side/thread and preserve callback cancellation semantics. |
| 1e | Wire client initialization, models and resource reloads. Add packaged assets and data from `src/main/resources` and `src/generated/resources` as their readers become available. Wire Fabric datagen and document regeneration. | Unfiltered `build -PfullSources` passes, the remapped JAR contains the intended resources, a clean JDK 21 dedicated server creates a world, and a JDK 21 client joins. |

**Registration timing.** Porting Lib beta.94 `DeferredRegister.register()` registers entries immediately in queue order. Call it from the initializer after the declarations it consumes and order dependent registries explicitly. For custom registries, distinguish built-in entries that need ID synchronization (`FabricRegistryBuilder` plus `SYNCED`) from datapack-loaded entries (`DynamicRegistries` plus `registerSynced` only when the client needs them). Check each registry's original role. Porting Lib beta.94 stores aliases but does not apply them; handle the existing `TConstruct.registerAliases` list separately during phase 2 and verify any alias promised by the parity scope.

**Datapack compatibility.** The current build packages only `src/fabric/resources`, even with `-PfullSources`. Stage resource directories alongside the code that loads them and exclude NeoForge metadata from the Fabric JAR. Keep IDs and datapack paths stable. The pinned Porting Lib reads `porting_lib:conditions` while 1,058 checked-in Tinkers generated JSON files contain `neoforge:conditions`. Prefer its existing NeoForge-shaped condition codecs where their behaviour matches. Confirmed in the phase 1c reload test: a `neoforge:conditions` key is ignored without an error, so the recipe loads even when the condition is false (the built-in condition `type` ids stay `neoforge:*`); a custom ingredient written with NeoForge's `type` instead of `fabric:type` can load silently as a plain item ingredient (a potion ingredient then accepts any potion); the global loot modifier list stays at `data/neoforge/loot_modifiers/global_loot_modifiers.json`. In Porting Lib's source the loot table id condition is registered as `porting_lib:loot_table_id`, not `neoforge:loot_table_id`. Check the remaining loader-specific keys and ingredient selectors the same way, then regenerate bundled data from the Fabric-aware generators or transform it at one controlled packaging boundary. Preserve original conditions and IDs, inspect the output, and do not hand-edit `src/generated`. Loading unchanged third-party NeoForge datapacks is outside the proposed first milestone.

**Runtime gate.** Use JDK 25 for Gradle/Loom and explicitly use JDK 21 for the game. Use a clean test world with Fabric API and the pinned Porting Lib modules, then smoke-test the remapped JAR in a minimal instance. The pinned Fabric GameTest API supports server tests through the `fabric-gametest` entrypoint and `-Dfabric-api.gametest`; use a regular client session for 1.21.1 client verification.

**Phase 2 handoff.** Publish the remapped Mantle artifact to `mavenLocal` for development and resolve it from Tinkers as a mod dependency. Add `mantle` to Tinkers' Fabric dependency metadata. Check that Fabric initializes Mantle before Tinkers, that both JARs boot together on a dedicated server, and that one real Tinkers registry entry and datapack resource load against Mantle. Keep Porting Lib versions aligned in both mods.

**References.** [Porting Lib 1.21.1 modules](https://github.com/Fabricators-of-Create/Porting-Lib/blob/1.21.1/README.md), [Fabric dynamic registries for 1.21.1](https://maven.fabricmc.net/docs/fabric-api-0.115.6%2B1.21.1/net/fabricmc/fabric/api/event/registry/DynamicRegistries.html), and [Alpha-s-Stuff Mantle 1.21.1](https://github.com/Alpha-s-Stuff/Mantle/tree/1.21.1). The latter still uses NeoForge deferred registration at `3006dcbf`. Exact API behaviour above was checked in the locally resolved Porting Lib `3.1.0-beta.94+1.21.1` and Fabric API `0.116.18+1.21.1` source JARs.

### First runtime checks

1. **Command argument (1a).** Keep the existing `ResourceOrTagKeyArgument.Info` and register it from `MantleFabric` via Fabric `ArgumentTypeRegistry`. Check a plain resource ID, a `#` tag ID and invalid input over a dedicated-server connection. If the full Mantle command tree is out of the slice, use a dev-only command so the real argument serializer is included in the command tree sent to the client. Check that the dev command is absent from the remapped JAR. A Java 21 runtime is already available through Prism's `java-runtime-delta`; select it for each game process explicitly.
2. **Registration helpers (1b).** Begin with `DeferredRegisterWrapper`, `EnumDeferredRegister`, `SynchronizedDeferredRegister`, `ItemDeferredRegister` and their holder types. Exercise exact namespacing and confirm a dependent factory resolves the already-bound holder. `BlockDeferredRegister` also imports signs, sign block entities and burnable items, so include that dependency group explicitly when bringing in the block/item path. For entities that have eggs, register the entity type before its egg factory reads the holder. For menus using an opening payload, Fabric's `ExtendedScreenHandlerType` needs a typed `StreamCodec`; define the codec with the first real menu caller so both sides agree on payload fields and order.
3. **Recipe and condition (1c).** Use `mantle:smelting` with vanilla items and compare the furnace result and cooking time against the fixture. Add `mantle:tag_filled` with a tag that changes from populated to empty across `/reload`. A second fixture should guard a missing optional entry with a false condition. Check that it is skipped cleanly and an unrelated valid recipe still loads.
4. **Custom ingredient (1c).** Use `mantle:potion` before `mantle:fluid_container` so the test does not depend on the transfer port. Fabric selects the serializer with `fabric:type`. Verify the matching potion passes, the same item with a different potion fails, and both behaviours survive a packet round-trip. Fabric's `requiresTesting()` must stay true for this ingredient because matching reads `DataComponents.POTION_CONTENTS`.
5. **First Tinkers consumer (phase 2).** Use `tconstruct:clear_glass` from `TinkerCommons` as the block/item registration target and `common/glass/clear_glass_pane.json` as a follow-on datapack fixture once the pane is also registered. Check that `/give` returns the registered block item, placement uses the registered block, and the pane recipe loads with the existing IDs. If `TinkerCommons` still pulls in too many unported classes, validate Mantle's registration contract with a dev-only consumer first.

## Per-package loop
1. Replace imports using the mapping skill.
2. Read the matching Hephaestus file if one exists.
3. Missing hook: use `tic-mixins`.
4. `tic-build` for the count; `tic-verify` for behaviour.

## Not checked yet
JEI/EMI Fabric versions for the plugin code, Json Things availability on Fabric, Sodium/Indium rendering, runtime behaviour of Porting Lib modules.

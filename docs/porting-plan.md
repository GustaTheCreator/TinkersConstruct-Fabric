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

Make it compile package by package: move a ported package from `src/main/java` into the default build only once it compiles, or keep porting against `-PfullSources` and watch the count. Decide at the start of phase 1.

## Per-package loop
1. Replace imports using the mapping skill.
2. Read the matching Hephaestus file if one exists.
3. Missing hook: use `tic-mixins`.
4. `tic-build` for the count; `tic-verify` for behaviour.

## Not checked yet
JEI/EMI Fabric versions for the plugin code, Json Things availability on Fabric, Sodium/Indium rendering, runtime behaviour of Porting Lib modules.

---
name: tic-neoforge-mapping
description: Translate NeoForge 1.21.1 APIs to Fabric API and Porting Lib in the Tinkers/Mantle port. Use for a `net.neoforged` import, "what replaces X on Fabric", porting a package, fluids/capabilities/events/networking/datagen replacements. Not for writing mixins (tic-mixins) or build errors in Gradle itself (tic-build).
---
# NeoForge → Fabric mapping

`PL` = `io.github.fabricators_of_create.porting_lib`. Class existence checked against beta.94 jars on 2026-12-03; behaviour not verified. Confirm signatures with `javap` or sources before use.

| NeoForge | Fabric side |
|---|---|
| `DeferredRegister/Holder/Item/Block` | `PL.registry.*`; call `register()` from the entrypoint, no event bus |
| `DeferredRegister` for custom registries | `PL.registry.RegistryBuilder` or Fabric `FabricRegistryBuilder`, `DynamicRegistries` |
| `FluidStack`, `FluidType` | `PL.fluids.*` (`long` droplets; Tinkers stays in mB, ×81 at the boundary, whole mB only) |
| `IFluidHandler`, `FluidAction` | Fabric `Storage<FluidVariant>` + `Transaction`; simulate = do not commit |
| `FluidTank` | `PL.transfer.fluid.FluidTank` (a Fabric storage) |
| `IItemHandler`, `ItemStackHandler` | `PL.transfer.item.ItemStackHandler`; Fabric `ItemStorage` |
| `Capabilities`, `RegisterCapabilitiesEvent` | Fabric `FluidStorage.SIDED`, `ItemStorage.SIDED`, own `BlockApiLookup` |
| `FluidIngredient`, `SizedFluidIngredient` | `PL.resources.fluids.crafting.*` |
| `ICustomIngredient`, `IngredientType`, `SizedIngredient` | `PL.resources.crafting.*` or Fabric `CustomIngredient` |
| `ICondition` | `PL.resources.conditions.*` or Fabric `ResourceConditions` (JSON keys differ: pick one) |
| Data maps | `PL.resources.data_maps.*` |
| Attachments | Fabric `AttachmentRegistry`; `PL.attributes` is unrelated |
| `ItemAbility`, `ItemAbilities` | `PL.tool.*` |
| Item extensions | `PL.item.extensions.*` (table in docs/porting-plan.md) |
| `IClientItemExtensions` etc. | `PL.client_extensions.*` |
| `IClientFluidTypeExtensions` | Fabric `FluidRenderHandlerRegistry`, `FluidVariantRendering` |
| `IGeometryLoader`, `IUnbakedGeometry` | `PL.models.geometry.*`; Fabric `ModelLoadingPlugin` |
| `ModelData`, `ModelProperty` | `PL.models.data.*`; Fabric `RenderDataBlockEntity` |
| `ModConfigSpec` | `PL.config.*` |
| `ExistingFileHelper`, `LanguageProvider`, tag/loot providers | `PL.data.*`; entrypoint via Fabric `FabricDataGenerator` |
| `IPayloadContext`, `PacketDistributor` | Fabric `PayloadTypeRegistry`, `ServerPlayNetworking`, `ClientPlayNetworking` |
| `@SubscribeEvent`, `NeoForge.EVENT_BUS` | Fabric callbacks, else `PL.entity.events.*`, `PL.level.events.*`, `PL.client_events.event.client.*` |
| Server start/stop | Fabric `ServerLifecycleEvents` |
| Creative tab events | Fabric `ItemGroupEvents` |
| Fuel, stripping | Fabric `FuelRegistry`, `StrippableBlockRegistry` |
| `accesstransformer.cfg` | access widener (`.accesswidener`, named namespace) |
| `@OnlyIn`, `Dist` | `@Environment(EnvType)`; client entrypoint |
| `ModList.isLoaded` | `FabricLoader.getInstance().isModLoaded` |

## Rules
- Fluids: every `int` amount becomes `long`; grep for literals (`90`, `810`, `1000`) and JSON amounts. Use `FluidConstants` / `FluidValues`, never a bare number.
- Never use `PL` when vanilla or Fabric API does it with the same effort.
- Search `git grep <ClassName> hephaestus/1.20.1` (or `hephaestus/1.21.1` in Mantle) for prior art; it is Forge-era API, adapt.
- A class missing here: add the row after you verify it.

Handoff: no event or hook exists → `tic-mixins`; compile count → `tic-build`; behaviour check → `tic-verify`.

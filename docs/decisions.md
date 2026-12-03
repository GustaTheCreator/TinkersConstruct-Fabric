# Decisions
2026-12-03 — Base: `vancevoj/neotinkers` 1.21.1-main (v37) with `vancevoj/neomantle` 1.21.1-main — most complete and active MIT 1.21.1 port; the version jump is already done, leaving the loader change.
2026-12-03 — Do not mix in official SlimeKnights Mantle 1.21 — neotinkers is built against neomantle, an independent port.
2026-12-03 — Fallback base: `SlimefunNewHorizons/TinkersConstruct` 1.21.1 — much closer to upstream history if neotinkers becomes unusable.
2026-12-03 — Use `Alpha-s-Stuff` Hephaestus (1.20.1) and its Mantle `1.21.1` branch as references only — Hephaestus is older content (3.6.4) and the Mantle branch stalled in 2024-12.
2026-12-03 — Porting Lib 3.1.0-beta.94+1.21.1 (pinned) plus Fabric API — it provides NeoForge-shaped registries, fluids, data and model APIs.
2026-12-03 — Fluid amounts stay in Tinkers mB (ingot = 90, bucket = 1000); convert ×81 only at the Fabric Transfer API boundary, moving whole mB only — the port must behave like normal Tinkers; droplets-native rejected.
2026-12-03 — Mojang mappings + Parchment 2024.11.17 — matches the base sources.
2026-12-03 — Loom 1.19.7, Gradle 9.8.2 on JDK 25, `--release 21` — Loom 1.19 requires a Java 25 build JVM.
2026-12-03 — Keep mod ids, packages and one source set — smaller diff against the base, easier updates.
2026-12-03 — Sibling repos with full history; pushed only to private GitHub repos (`origin`), upstream push URLs disabled — nothing public without approval.
2026-12-03 — Made both Fabric repositories public on GitHub — the owner approved public access to the work-in-progress ports.
2026-12-03 — Compile ported Mantle classes in place with a temporary Gradle include list — each slice stays buildable while Java packages and file locations remain stable for upstream updates.
2026-12-03 — Bundle Porting Lib `gui_utils`, `gametest` and `render_types` in both mods — `base`, `core` and `model_loader` depend on them, and without them 22 bundled modules were silently not loaded outside the dev environment.
2026-12-03 — Ported Mantle register wrappers expose `register()` without an event bus — Porting Lib registers immediately, so the initializer sets the order.
2026-12-03 — Add Mantle sign blocks to the vanilla sign block entity types as well as `mantle:sign` / `mantle:hanging_sign` — vanilla validates the state against the type the sign constructor passes up, NeoForge does not.
2026-12-03 — Forward Porting Lib `BlockToolModificationEvent` to `StrippableLogBlock` — the Porting Lib axe hook only fires the event.
2026-12-03 — Widen `WoodType.register` and `BlockSetType.register` with a Mantle access widener — both are private in vanilla and public on NeoForge.
2026-12-03 — Port the menu, argument type and fluid register wrappers with their first caller — menus need a typed payload codec, Fabric argument registration already writes the registry, fluids belong to phase 1d.
2026-12-03 — `slimeknights.mantle.Mantle` keeps only loader-independent statics; setup lives in `MantleFabric` and each ported slice adds its registrations back — the NeoForge `@Mod` wiring cannot compile on Fabric, and upstream keeps the full list.
2026-12-03 — Datapack sync helpers moved from `JsonHelper` to `NetworkWrapper` — `JsonHelper` is needed by recipe loading, while networking is ported in phase 1d.
2026-12-03 — Use Porting Lib condition, ingredient and loot APIs and register directly into its registries — they keep the NeoForge shape, and reading the registry field creates it regardless of entrypoint order.
2026-12-03 — Do not register the `mantle:set_fluid` loot function or the `potion_display`, `fluid_container`, `item_name` and `nbt_name` ingredients yet — fluid ones wait for phase 1d, the others for their first caller.

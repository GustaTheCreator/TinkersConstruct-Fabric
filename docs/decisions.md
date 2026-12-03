# Decisions
2026-12-03 — Base: `vancevoj/neotinkers` 1.21.1-main (v37) with `vancevoj/neomantle` 1.21.1-main — most complete and active MIT 1.21.1 port; the version jump is already done, leaving the loader change.
2026-12-03 — Do not mix in official SlimeKnights Mantle 1.21 — neotinkers is built against neomantle, an independent port.
2026-12-03 — Fallback base: `SlimefunNewHorizons/TinkersConstruct` 1.21.1 — much closer to upstream history if neotinkers becomes unusable.
2026-12-03 — Use `Alpha-s-Stuff` Hephaestus (1.20.1) and its Mantle `1.21.1` branch as references only — Hephaestus is older content (3.6.4) and the Mantle branch stalled in 2024-12.
2026-12-03 — Porting Lib 3.1.0-beta.94+1.21.1 (pinned) plus Fabric API — it provides NeoForge-shaped registries, fluids, data and model APIs.
2026-12-03 — PROPOSED, not confirmed: fluid amounts in Fabric droplets (ingot = `FluidConstants.INGOT`) — interoperates with other Fabric mods, as Hephaestus did; datapack amounts must be converted. Alternative: keep mB inside and convert ×81 only at the Transfer API boundary.
2026-12-03 — Mojang mappings + Parchment 2024.11.17 — matches the base sources.
2026-12-03 — Loom 1.19.7, Gradle 9.8.2 on JDK 25, `--release 21` — Loom 1.19 requires a Java 25 build JVM.
2026-12-03 — Keep mod ids, packages and one source set — smaller diff against the base, easier updates.
2026-12-03 — Sibling repos with full history, local only, push disabled — nothing published without approval.

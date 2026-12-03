---
name: tic-mixins
description: Decide and write mixins and access wideners in the Tinkers/Mantle Fabric port. Use for a NeoForge hook with no Fabric or Porting Lib equivalent, converting accesstransformer.cfg, "mixin failed to apply". Not for import-for-import replacements (tic-neoforge-mapping) or unrelated crashes (debug).
---
# Mixins and access wideners

Decision order adapted from the `fabric-mixins` skill in `vvs1off/fabric-skills` (MIT).

## Order of preference
1. Fabric API event or registry.
2. Porting Lib interface or event.
3. Data (tags, components, loot, recipes).
4. Accessor / invoker mixin.
5. Access widener entry.
6. Injector. Prefer MixinExtras (`@WrapOperation`, `@ModifyExpressionValue`, `@ModifyReturnValue`) over `@Redirect`; never `@Overwrite`.

A comment above each injector says which NeoForge hook it replaces and why 1–5 did not work. Find what NeoForge patched there first: the hook's call sites define the target.

## Rules
- Confirm every target in generated sources (`./gradlew genSources`). Never from memory.
- Config: `<modid>.mixins.json`, `compatibilityLevel` `JAVA_21`, `injectors.defaultRequire` 1.
- Prefix added members `tconstruct$` / `mantle$`; mark them `@Unique`.
- Client targets go in the `client` list.
- "Cannot remap" at compile time is an error.
- Common targets are shared with Porting Lib, Lithium and Sodium: inject narrowly.

## Access transformers → access widener
AT names are Mojang names with SRG-style syntax; widener syntax is `accessible|extendable|mutable class|method|field owner name descriptor`. Convert only entries the compiler asks for. Declare `accessWidenerPath` in `loom {}` and `accessWidener` in `fabric.mod.json`. Run `./gradlew validateAccessWidener`.

## Debugging
JVM argument `-Dmixin.debug.export=true` writes transformed classes to `run/.mixin.out`. Read the exported class, not the source mixin.

Handoff: unknown cause of a crash → `debug`; verify the restored behaviour → `tic-verify`.

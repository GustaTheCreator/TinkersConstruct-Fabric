# Architecture

## Overview
Two Fabric mods. Tinkers' Construct depends on Mantle. Game logic comes unchanged from the NeoForge 1.21.1 ports; only the loader layer is replaced.

```
Tinkers' Construct (this repo)
  └─ Mantle (../Mantle)
       ├─ Porting Lib (NeoForge-shaped APIs, jar-in-jar)
       ├─ Fabric API
       └─ own mixins + access widener (hooks nobody provides)
```

## Components and responsibilities
| Area | Packages (`slimeknights.tconstruct.*`) |
|---|---|
| Core API: materials, modifiers, tool definitions, recipes | `library` |
| Tools, parts, modifiers | `tools` |
| Smeltery, casting, tanks | `smeltery`, `fluids` |
| Stations and tables | `tables` |
| Blocks, items, world generation, gadgets | `common`, `shared`, `world`, `gadgets` |
| Recipe viewers, other mods | `plugin` |

## Data model / storage
Vanilla registries, data components, datapack JSON under `data/<ns>/` (singular 1.21 folders). Ids stay identical to the base port.

## Key flows
Melt: item → melting recipe → fluid in smeltery → faucet → casting table → part. Build: parts + material data → tool stack (data components) → modifiers.

## External services / integrations
None at runtime. Build repositories: Fabric, Parchment, `mvn.devos.one`, jitpack (one artifact).

## Constraints and trade-offs (link docs/decisions.md)
- Fabric Transfer API replaces NeoForge capabilities; internal amounts stay in mB and convert ×81 at the boundary, transactions instead of `FluidAction.SIMULATE`.
- Vanilla never calls NeoForge item/block extension methods: each needs a Porting Lib interface, a Fabric API hook or a mixin.

## Directory layout
- `src/fabric/` Fabric entrypoint and metadata (the only code built by default)
- `src/main/`, `src/generated/`, `src/test/` unported upstream sources and data
- `.agents/skills/` project skills

References (git remotes, read with `git show hephaestus/1.20.1:<path>`): `neotinkers` (base), `hephaestus` (Forge-to-Fabric solutions, 1.20.1), `slimeknights` (upstream).

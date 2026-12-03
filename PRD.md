# PRD — Tinkers' Construct for Fabric 1.21.1

## Problem
Tinkers' Construct 3 has no Minecraft 1.21.1 Fabric version. The Fabric port Hephaestus stops at 1.20.1.

## Users
Fabric 1.21.1 players and modpack makers. First user: the author's own Prism Launcher instance.

## Goals / Non-goals
Goals: playable Tinkers' Construct on Fabric 1.21.1 with the content of the base port; datapack layout and ids unchanged.
Non-goals: new content, other Minecraft versions, NeoForge builds, compatibility with NeoForge addons, worlds migrated from 1.20.1 Hephaestus.

## Requirements (numbered, each testable)
1. `./gradlew build -PfullSources` succeeds for Mantle and Tinkers.
2. A dedicated server with only Fabric API, Mantle and Tinkers starts and creates a world.
3. A client reaches a world without mixin errors in the log.
4. A part can be cast in the smeltery, a tool assembled at the stations, used, damaged and repaired.
5. Smeltery tanks, drains and faucets interoperate with other mods through the Fabric Transfer API.
6. Modifier behaviour that needs item hooks (list in docs/porting-plan.md) works as on NeoForge.
7. Recipes are visible in a recipe viewer (JEI or EMI).

## Acceptance criteria
Requirements 1–6 pass, with GameTests for 4–6; requirement 7 checked by hand.

## Milestones
See phases in docs/porting-plan.md.

## Risks / assumptions
- Official NeoForge 1.21 Tinkers may change APIs and data formats; moving to it later is a second port.
- Porting Lib 1.21.1 is beta and snapshot-only.
- Large job: 603 Mantle + 1963 Tinkers Java files.
- Unofficial port: name and branding must not suggest SlimeKnights endorsement.

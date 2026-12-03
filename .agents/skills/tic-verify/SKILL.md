---
name: tic-verify
description: Prove ported Tinkers/Mantle behaviour in the game or in tests. Use for GameTests, unit tests, runClient/runServer smoke checks, reading game logs, choosing in-game debugging tools. Not for finding the cause of a failure (debug) or test-plan writing (qa).
---
# Verify

Cheapest first. None of this is configured yet; add the setup with the first ported feature.

1. **Compile + boot:** `./gradlew runServer` (user must accept EULA), then `run/logs/latest.log`: grep `Mixin`, `ERROR`, `Missing`.
2. **Unit tests** for pure logic and codecs: `testImplementation "net.fabricmc:fabric-loader-junit:${loader_version}"`, `useJUnitPlatform()`; registry access needs vanilla bootstrap.
3. **Server GameTests** for blocks, recipes, fluids, tools: `fabric-gametest` entrypoint, class implements `FabricGameTest`, run config with `-Dfabric-api.gametest`. Client GameTests do not exist on 1.21.1.
4. **Client by agent:** `denfry/mcpfabric` (MIT) as `modLocalRuntime` in `runClient`, MCP server `npx -y mcpfabric-mcp-server`. Log, crash and registry tools need `enableDevTools`, screen clicks need `enableUiControl`; turn them on in the dev run only. Needs a game that boots. Installing it or registering the server needs approval.
5. **Real modpack:** `prismlauncher.exe --launch <instance> --world <save>`; launches only, so read `logs/latest.log` afterwards. Copying jars into the user's instance needs approval.

## Isolated runtime gate (dedicated server + Prism client)
Follow the in-game verification rule in the Obsidian note `Minecraft Mods`; never use the user's play instance.
- Server: fresh temp folder, Fabric server launcher, Java 21, bound to 127.0.0.1; `eula=true` only with the user's acceptance.
- Client: temporary Prism instance (the jar, Fabric API, mcpfabric); leave test-only mods on the server. Launch with `prismlauncher.exe --launch <id> --server 127.0.0.1:<port>`.
- A running Prism may report a new instance ID `resolves to nothing`: create and remove a dummy folder in `instances` to force a rescan.
- mcpfabric: set `instanceName` in the instance config and `MCPFABRIC_INSTANCE` on the MCP side; old bridge files may share the port. Never print tokens.
- On a joined client, server-side tools such as `run_command` and `query_entities` fail with `no_server`. Type commands into the server console through its stdin (no op needed), or use `send_chat` with a leading `/`.
- Afterwards: close only your client, stop the server, keep log excerpts outside the instance, delete the temp instance and server.

## Debugging aids
- IDE debug of `runClient`; JetBrains Runtime with `-XX:+AllowEnhancedClassRedefinitionHotswapping` for hotswap.
- `-Dmixin.debug.export=true` for mixin output.
- spark for tick and render cost.

## Report
State what ran, the result, and what was not checked. A green `build` without `-PfullSources` covers only the sources included by the default build.

Handoff: failing check with unknown cause → `debug`; cause is a missing hook → `tic-mixins`.

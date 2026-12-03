---
name: tic-verify
description: Prove ported Tinkers/Mantle behaviour in the game or in tests. Use for GameTests, unit tests, runClient/runServer smoke checks, reading game logs, choosing in-game debugging tools. Not for finding the cause of a failure (debug) or test-plan writing (qa).
---
# Verify

Cheapest first. None of this is configured yet; add the setup with the first ported feature.

1. **Compile + boot:** `./gradlew runServer` (user must accept EULA), then `run/logs/latest.log`: grep `Mixin`, `ERROR`, `Missing`.
2. **Unit tests** for pure logic and codecs: `testImplementation "net.fabricmc:fabric-loader-junit:${loader_version}"`, `useJUnitPlatform()`; registry access needs vanilla bootstrap.
3. **Server GameTests** for blocks, recipes, fluids, tools: `fabric-gametest` entrypoint, class implements `FabricGameTest`, run config with `-Dfabric-api.gametest`. Client GameTests do not exist on 1.21.1.
4. **Client by agent:** `denfry/mcpfabric` (MIT; mod already in the user's v4.1 instance) as `modLocalRuntime` in `runClient`, MCP server `npx -y mcpfabric-mcp-server`. Log, crash and registry tools need `enableDevTools`, screen clicks need `enableUiControl`; turn them on in the dev run only. Needs a game that boots. Installing it or registering the server needs approval.
5. **Real modpack:** `prismlauncher.exe --launch <instance> --world <save>`; launches only, so read `logs/latest.log` afterwards. Copying jars into the user's instance needs approval.

## Debugging aids
- IDE debug of `runClient`; JetBrains Runtime with `-XX:+AllowEnhancedClassRedefinitionHotswapping` for hotswap.
- `-Dmixin.debug.export=true` for mixin output.
- spark for tick and render cost.

## Report
State what ran, the result, and what was not checked. A green `build` without `-PfullSources` proves only the skeleton.

Handoff: failing check with unknown cause → `debug`; cause is a missing hook → `tic-mixins`.

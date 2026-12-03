---
name: tic-build
description: Build and measure the Tinkers/Mantle Fabric port with Gradle and Loom. Use for "build it", error count, dependency resolution failures, Java or Loom version errors, bumping versions in gradle.properties. Not for choosing API replacements (tic-neoforge-mapping) or in-game checks (tic-verify).
---
# Build

## Commands (Git Bash; set JAVA_HOME to a JDK 25)
- Gate: `./gradlew build` in `../Mantle`, then here. Builds the scope listed in each `build.gradle`.
- Count: `./gradlew compileJava -PfullSources --console=plain > ../baseline.log 2>&1`, then read the `N errors` line.
- Biggest buckets: `grep -oE 'error: .*' ../baseline.log | sort | uniq -c | sort -rn | head`
- Missing symbols follow missing packages: fix `package ... does not exist` first.

## Known failures
| Message | Fix |
|---|---|
| `requires at least JVM runtime version 25` | Gradle is on JDK 21; use 25 |
| `Could not find ...Porting-Lib` | needs `https://mvn.devos.one/snapshots/` |
| `Could not find com.github.Chocohead:Fabric-ASM` | jitpack repository, filtered to that group |
| Only 100 errors shown | `-Xmaxerrs 100000` is already set; keep it |

## Rules
- Pin versions; no `-SNAPSHOT` Loom, no `+` ranges.
- Never commit machine paths (`org.gradle.java.home` belongs in `~/.gradle/gradle.properties`).
- Porting Lib bump: all modules share `port_lib_version`.
- A new module goes into `port_lib_modules`; a new non-Porting-Lib dependency needs the user's approval.
- Fabric Loader silently skips a bundled mod with a missing dependency, and the dev classpath hides it. After changing `port_lib_modules`, boot the built jar outside dev and check the loaded mod list.
- Do not accept the Minecraft EULA for the user (`runServer` needs it).

Handoff: errors that are API differences → `tic-neoforge-mapping`; build green and behaviour unproven → `tic-verify`.

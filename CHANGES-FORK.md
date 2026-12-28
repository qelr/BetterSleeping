# BetterSleeping 4.0.2-qelr.1

Unofficial build of [BetterSleeping](https://github.com/Nuytemans-Dieter/BetterSleeping) by vallas (Nuytemans-Dieter) and contributors, based on the last commit of the original project (May 26, 2023). It is not made or supported by the original author. Licensed under the Apache License 2.0, like the original.

## Fixes

Each one is also a pull request to the original project.

| Fix | Pull request |
|---|---|
| Plugin did not start on a new installation | [#317](https://github.com/Nuytemans-Dieter/BetterSleeping/pull/317) |
| Game rules are restored correctly after a server crash | [#321](https://github.com/Nuytemans-Dieter/BetterSleeping/pull/321) |
| The sleeping percentage is set again on newer Minecraft versions | [#323](https://github.com/Nuytemans-Dieter/BetterSleeping/pull/323) |
| Worlds disabled in the config are left alone | [#332](https://github.com/Nuytemans-Dieter/BetterSleeping/pull/332) |
| GSit support is enabled again | [#333](https://github.com/Nuytemans-Dieter/BetterSleeping/pull/333) |
| Sleeping animations stop on `/bs reload` | [#335](https://github.com/Nuytemans-Dieter/BetterSleeping/pull/335) |
| The next night is no longer skipped after skipping a daytime thunderstorm | [#330](https://github.com/Nuytemans-Dieter/BetterSleeping/pull/330) |
| NPCs are not counted as players that need to sleep | [#329](https://github.com/Nuytemans-Dieter/BetterSleeping/pull/329) |
| Sleeper commands run without buffs | [#327](https://github.com/Nuytemans-Dieter/BetterSleeping/pull/327) |
| On screen messages work for players without a join event | [#328](https://github.com/Nuytemans-Dieter/BetterSleeping/pull/328) |
| Polish and Ukrainian can be selected | [#326](https://github.com/Nuytemans-Dieter/BetterSleeping/pull/326) |
| API: `removeSleeper` removes the player instead of adding them | [#320](https://github.com/Nuytemans-Dieter/BetterSleeping/pull/320) |
| The project builds with a clean Maven cache, and the unit tests run again | [#315](https://github.com/Nuytemans-Dieter/BetterSleeping/pull/315) |

## Other changes

- The anonymous usage statistics (bStats) are off, because they would be counted for the original project.
- The version is `4.0.2-qelr.1`.

## Changed files

- `pom.xml`
- `src/main/java/be/betterplugins/bettersleeping/BetterSleeping.java`
- `src/main/java/be/betterplugins/bettersleeping/api/BetterSleepingAPI.java`
- `src/main/java/be/betterplugins/bettersleeping/hooks/GSitListener.java`
- `src/main/java/be/betterplugins/bettersleeping/listeners/BuffsHandler.java`
- `src/main/java/be/betterplugins/bettersleeping/messaging/ScreenMessenger.java`
- `src/main/java/be/betterplugins/bettersleeping/model/ConfigContainer.java`
- `src/main/java/be/betterplugins/bettersleeping/model/sleeping/SleepWorld.java`
- `src/main/java/be/betterplugins/bettersleeping/model/sleeping/SleepWorldManager.java`
- `src/main/java/be/betterplugins/bettersleeping/model/world/WorldState.java`
- `src/main/java/be/betterplugins/bettersleeping/model/world/WorldStateHandler.java`
- `src/main/java/be/betterplugins/bettersleeping/runnables/SleepRunnable.java`
- `src/main/resources/plugin.yml`
- `src/test/java/api/BetterSleepingAPITest.java`
- `src/test/java/be/betterplugins/bettersleeping/hooks/GSitListenerTest.java`
- `src/test/java/messaging/ScreenMessengerTest.java`
- `src/test/java/model/BuffsHandlerTest.java`
- `src/test/java/model/ConfigContainerTest.java`
- `src/test/java/model/sleeping/SleepWorldManagerTest.java`
- `src/test/java/model/sleeping/SleepWorldTest.java`
- `src/test/java/model/world/WorldStateHandlerTest.java`
- `src/test/java/runnables/SleepRunnableTest.java`

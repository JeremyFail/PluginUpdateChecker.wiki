# PluginUpdateChecker

**PluginUpdateChecker** is a small library for Spigot/Paper plugin authors. Add it to your plugin, shade and relocate it, then call it from `onEnable` (or elsewhere) to compare your plugin’s version to a remote "latest" string and optionally notify the console and players.

- **Not a plugin** - there is no `plugin.yml`; it is code you embed.
- **Threading** - fetches run async; events and Bukkit-facing callbacks run sync on the main thread.
- **Issues & releases** - [Issues](https://github.com/JeremyFail/PluginUpdateChecker/issues) · [Releases](https://github.com/JeremyFail/PluginUpdateChecker/releases)

## Wiki pages (detailed docs)

1. [Building and shading](wiki-Building-and-shading.md) - `mvn package`, dependency, Maven Shade, relocation.
2. [Version sources and comparison](wiki-Version-sources-and-comparison.md) - GitHub, plain URL, custom supplier; Maven-style compare.
3. [Running checks, scheduler, HTTP](wiki-Checks-scheduler-and-HTTP.md) - `checkNow`, repeating schedule, User-Agent, timeouts.
4. [Events, callbacks, notifications](wiki-Events-callbacks-notifications.md) - `PluginUpdateCheckEvent`, success/failure hooks, console/player output, join notices.
5. [Links, state, relocation, types](wiki-Links-state-and-types.md) - download URLs, getters, relocation warning, chat stack, package list.

> **Note:** When this content is pasted into the GitHub Wiki, update the links above to point to your wiki pages (or use wiki sidebar navigation instead of relative `.md` links).

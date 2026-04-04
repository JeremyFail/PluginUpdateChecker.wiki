# Link setters

| Setter | Use |
|--------|-----|
| `setDownloadUrl(String)` | Single download URL |
| `setDownloadUrls(String freeUrl, String paidUrl)` | Paid + free; labels via `setDownloadLinkLabels` (defaults “Free” / “Paid”) |
| `setChangelogUrl`, `setDonationUrl`, `setSupportUrl` | Optional URLs for chat (console box includes support/donate, **not** changelog body) |

# `getAppropriateDownloadLinks()`

Ordered list for messaging:

- Both paid+free and **not** on paid build: **paid first**, then free.
- On **paid** build: **paid** only (or free if paid URL missing).
- Single `setDownloadUrl` or only one of free/paid: one link as appropriate.

`setUsingPaidVersion(boolean)` affects this list and the default User-Agent (`paid` segment).

# State getters

| Method | Notes |
|--------|--------|
| `getLatestVersion()` | Last **successful** remote string, or `null` |
| `getCurrentVersion()` | Installed string used for comparison |
| `getLastCheckResult()` | After a **failed** check: `UNKNOWN`. After **success**: `NEW_VERSION_AVAILABLE` or `RUNNING_LATEST_VERSION` |
| `isUsingLatestVersion()` | String equality between current and last successful latest |
| `hasBeenChecked()` | `true` once a check has been **started** |
| `isUsingPaidVersion()` | Mirror of `setUsingPaidVersion` |
| `getChangelogLink()`, `getDonationLink()`, `getSupportLink()` | Configured URLs |
| Notify / color getters | `isNotifyRequestorsOnCheck`, `isNotifyOperatorsOnJoin`, `getNotifyPermission`, `isSuppressUpToDateConsoleMessage`, `isNotifyRequestorsWhenUpToDate`, `isColoredConsoleOutput` |

# Relocation guard

If classes remain in `com.failprooftech.pluginupdatechecker`, the **first** constructed checker logs a **warning** encouraging relocation when shading.

# Chat stack (Spigot / Paper)

Messages use **BungeeCord `TextComponent`** (`net.md_5.bungee.api.chat`). On **Paper**, when `BungeeComponentSerializer` and `Player#sendMessage(Component)` exist, the bridge sends through Adventure; otherwise `Player.Spigot#sendMessage(BaseComponent...)`.

# Types reference (packages)

- `com.failprooftech.pluginupdatechecker.PluginUpdateChecker`
- `com.failprooftech.pluginupdatechecker.RemoteVersionSupplier`
- `com.failprooftech.pluginupdatechecker.UpdateCheckResult`
- `com.failprooftech.pluginupdatechecker.VersionCompare` (`isRemoteNewerThanInstalled`)
- `com.failprooftech.pluginupdatechecker.UserAgentBuilder`
- `com.failprooftech.pluginupdatechecker.event.PluginUpdateCheckEvent`
- `com.failprooftech.pluginupdatechecker.notify.UpdateSuccessCallback`
- `com.failprooftech.pluginupdatechecker.scheduler.UpdateScheduler`, `BukkitUpdateScheduler`
- `com.failprooftech.pluginupdatechecker.source.GitHubReleasesSupplier`, `PlainTextUrlSupplier` (public for advanced reuse)

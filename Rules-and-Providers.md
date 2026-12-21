# Rules and providers

The SDK categorizes executables into categories such as `Game`, `Tool.Drawing`, `Tool.Coding`, `Tool.3D`, `Tool.Capture`, `Tool.RemoteAccess`, `Tool.Customization`, `Tool.GameEmulation`, `Tool.Gaming`, `Tool.Launcher`, `Browser`, `Communication`, `Media`, `Productivity`, and `System`. Unmatched applications are reported as `Unknown`. You can use custom categories with dot-separated alphanumeric segments.

## Add a rule

```csharp
var rules = new AppRules([
    new AppRule(AppCategories.Drawing, "My Drawing App", "MyDrawingApp.exe",
        CompanyName: "My Studio")
]);

var monitor = new AppMonitor(rules);
```

For JSON, load an array with `AppRules.FromJson(stream)` or set `WAC_RULES_FILE` in the API. See the [JSON examples](https://github.com/i218/WindowsAppClassifier/blob/main/examples/rules.json). The caller owns the JSON stream.

The first custom match wins within the custom rule list. All populated match fields must agree case-insensitively. `executable` is a file name with its extension. `productName`, `companyName`, and `originalFilename` come from EXE version resources. Prefer an exact product and publisher pair when an EXE name is shared.

## Match order

1. A Minecraft Java client match when this detector is enabled, or a confirmed Steam game type.
2. Custom rules, then built-in rules.
3. A confirmed Epic game when no Steam installation matches.
4. The active application catalog, followed by `Unknown` if there is no match.

Use `includeImportedCatalog: false` to disable the bundled catalog. Use `WithCatalog(stream)` to replace it with a local JSON catalog. The Online edition also supports an [explicit load from GitHub](https://github.com/i218/WindowsAppClassifier/wiki/CSharp-SDK#load-the-github-catalog-explicitly). The [catalog maintenance page](https://github.com/i218/WindowsAppClassifier/wiki/Maintaining-the-Catalog) covers source updates.

## Local provider metadata

| Provider | Local evidence | Fields |
| --- | --- | --- |
| Steam | Library metadata, install manifests, and the local app-info cache | `AppId`, `Name`, `Type`, `GenreIds`, `TagIds` |
| Epic Games Store | Launcher `.item` manifests and the installed index | `CatalogNamespace`, `CatalogItemId`, `AppName`, `Name`, `IsGame` |

Providers match the running executable's location against local installation data and refresh in memory about once per minute. Steam rule fields include `steamAppId`, `steamType`, `steamGenreId`, and `steamTagId`.

Epic game classification requires a completed, executable game installation and a match against the declared launch executable or main-window process. A helper can have Epic metadata while retaining its ordinary category. A stale installation path can be recovered from the local index when all three IDs match a single path.

## Windows package identity and Xbox

When Windows reports the package family of a running process, the snapshot includes `packageFamilyName`. Rules can match it with `packageFamilyName` in JSON or `AppRule.PackageFamilyName` in C#. Built-in rules match both the executable name and package family for the Xbox app and Xbox Game Bar. Package membership alone does not classify a process as a game. The monitor does not read Xbox play history or account data.

## Optional NVIDIA profiles

Use `new AppMonitor(includeNvidiaProfiles: true)` or set `WAC_NVIDIA_PROFILES_ENABLED=1` in the HTTP API environment. When enabled, the monitor queries the installed driver's read-only NVAPI interface using the full executable path. It returns a predefined profile name as `nvidia.name` when there is a match. Custom rules may require it through `nvidiaProfileName`. A profile alone does not assign a category. The monitor does not report custom driver profiles, executable paths, or command lines. If NVAPI is unavailable, monitoring continues without this field.

## Optional Minecraft Java detection

Use `new AppMonitor(includeNvidiaProfiles: false, includeMinecraftJava: true)` or set `WAC_MINECRAFT_JAVA_ENABLED=1` for the HTTP API. The detector recognizes the launch entry points used by Mojang, Fabric, Quilt, Forge, NeoForge, Prism Launcher and MultiMC. Shared bootstrap entry points also require a client launch target. Recognized instances appear as one `Minecraft: Java Edition` entry in `Game`, even when multiple Java executables or modpacks are running. Other Java applications retain their normal classification.

The detector reads launch arguments locally and transiently only for `java.exe` and `javaw.exe`. It does not expose arguments, credentials, paths, loader versions, mod lists, or profile names. It does not read argument files, logs, launcher accounts, or mod files. No provider API requests are made. An unreadable command line or an opaque launch target provides no match. The detector reports a client launch process and does not determine whether a world has loaded.

Both editions embed the [client signature table](https://github.com/i218/WindowsAppClassifier/blob/v1.2.0/catalog/minecraft-java.json). A separate [maintenance workflow](https://github.com/i218/WindowsAppClassifier/wiki/Maintaining-the-Catalog#review-minecraft-launch-signatures) checks upstream changes for review.

## Discord

The desktop client can be identified locally by its executable metadata. The initial manually reviewed application rules were checked against a supplied Discord application catalog snapshot. The runtime does not query Discord or read accounts or activity history.

## Remote access

Both editions include built-in `Tool.RemoteAccess` rules for Parsec (`parsecd.exe`), AnyDesk (`AnyDesk.exe`), and TeamViewer (`TeamViewer.exe`, `TeamViewerQS.exe`, and `TeamViewer_Service.exe`). QuickSupport and the TeamViewer service have separate display names. Remote Desktop Connection requires `mstsc.exe` and Microsoft Corporation version metadata.

These rules identify executables. Parsec and AnyDesk can use the same executable across roles. A match gives no evidence of session direction, view-only access, or control permissions.

## Publisher-verified executable rules

Additional built-in rules use exact executable names reviewed individually against publisher documentation. Game clients and launchers are checked separately. Ambiguous names, generic launchers, and anti-cheat executables do not establish a game identity.

- [Riot Games support](https://support.riotgames.com/en-us/riot/security/configure-your-firewall/) documents the game clients for League of Legends, VALORANT, and Legends of Runeterra, along with the Riot and League clients.
- [CD PROJEKT RED support](https://support.cdprojektred.com/en/cyberpunk/pc/sp-technical/issue/1568/contact-to-support), [Supergiant Games support](https://www.supergiantgames.com/faqs/hades/), and [Warframe support](https://support.warframe.com/hc/en-us/articles/360044025712-Update-failed) document the Windows game binaries for Cyberpunk 2077, Hades, and Warframe.
- [OBS Studio documentation](https://obsproject.com/kb/portable-mode) identifies `obs64.exe` for capture, including portable installations. The [Blender manual](https://docs.blender.org/manual/en/latest/advanced/command_line/launch/windows.html) identifies `blender.exe` for 3D modeling.

# Rules and providers

The SDK categorizes executables into `Game`, `Tool.Drawing`, `Tool.Coding`, `Tool.Capture`, `Tool.Customization`, `Tool.GameEmulation`, `Tool.Gaming`, `Browser`, `Communication`, `Media`, `Productivity`, `System`, and `Unknown`. You can use custom categories with dot-separated alphanumeric segments.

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

1. A confirmed Steam game type.
2. Custom rules, then built-in rules.
3. A confirmed Epic game when no Steam installation matches.
4. Bundled catalog rules, followed by `Unknown` if there is no match.

Use `includeImportedCatalog: false` to disable the bundled catalog. Use `WithCatalog(stream)` to replace it with a local JSON catalog. The [catalog maintenance page](https://github.com/i218/WindowsAppClassifier/wiki/Maintaining-the-Catalog) covers source updates.

## Local provider metadata

| Provider | Local evidence | Fields |
| --- | --- | --- |
| Steam | Library metadata, install manifests, and the local app-info cache | `AppId`, `Name`, `Type`, `GenreIds`, `TagIds` |
| Epic Games Store | Launcher `.item` manifests and the installed index | `CatalogNamespace`, `CatalogItemId`, `AppName`, `Name`, `IsGame` |

Providers match the running executable's location against local installation data and refresh in memory about once per minute. Steam rule fields include `steamAppId`, `steamType`, `steamGenreId`, and `steamTagId`.

Epic game classification requires a completed, executable game installation and a match against the declared launch executable or main-window process. A helper can have Epic metadata while retaining its ordinary category. A stale installation path can be recovered from the local index when all three IDs match a single path.

# Getting started

WindowsAppClassifier is a C#/.NET SDK for Windows. Target `net10.0-windows` in a C# host. The separate HTTP API requires ASP.NET Core Runtime 10 on Windows when running a release ZIP.

## Install a release package

Download an SDK `.nupkg` from the [v1.2.0 release](https://github.com/i218/WindowsAppClassifier/releases/tag/v1.2.0) into a local feed directory. Use one edition per application.

| Package | Application catalog |
| --- | --- |
| `WindowsAppClassifier` (Offline) | Bundles the generated catalog and manually reviewed executable rules. |
| `WindowsAppClassifier.Online` | Bundles the generated catalog. The host can explicitly fetch the current manually reviewed executable rules from GitHub. |

```powershell
$feed = Read-Host 'Folder containing the downloaded .nupkg'
dotnet add package WindowsAppClassifier --version 1.2.0 --source $feed
# For Online, use this command in place of the Offline command.
# dotnet add package WindowsAppClassifier.Online --version 1.2.0 --source $feed
```

Keep the feed available for subsequent restores. For a source checkout, add a project reference to [WindowsAppClassifier.csproj](https://github.com/i218/WindowsAppClassifier/blob/v1.2.0/src/WindowsAppClassifier/WindowsAppClassifier.csproj). Use the [C# SDK guide](https://github.com/i218/WindowsAppClassifier/wiki/CSharp-SDK) to capture an initial snapshot or subscribe to changes.

## Run the source example

From the checkout root on Windows with the .NET 10 SDK installed:

```powershell
$env:DOTNET_CLI_TELEMETRY_OPTOUT = '1'
dotnet run --project examples/DirectIntegration
```

The console example starts the monitor in its current Windows session and exits on Ctrl+C. Build-time dependency restore may contact configured NuGet sources. Process monitoring uses local data.

To use the release ZIP with a local service, follow the [Local HTTP API](https://github.com/i218/WindowsAppClassifier/wiki/Local-HTTP-API) guide.

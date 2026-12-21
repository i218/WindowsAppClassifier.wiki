# Getting started

WindowsAppClassifier is a C#/.NET SDK for Windows. Target `net10.0-windows` in a C# host. The separate HTTP API requires ASP.NET Core Runtime 10 on Windows when running a release ZIP.

## Install the SDK from NuGet

Install version `1.2.1` from the directory containing your Windows C# project. Choose one edition per application.

| Package | Application catalog |
| --- | --- |
| [`WindowsAppClassifier` (Offline)](https://www.nuget.org/packages/WindowsAppClassifier/1.2.1) | Bundles the generated catalog and manually reviewed executable rules. |
| [`WindowsAppClassifier.Online`](https://www.nuget.org/packages/WindowsAppClassifier.Online/1.2.1) | Bundles the generated catalog. The host can explicitly fetch the current manually reviewed executable rules from GitHub. |

**Offline**

```powershell
dotnet add package WindowsAppClassifier --version 1.2.1 --source https://api.nuget.org/v3/index.json
```

**Online**

```powershell
dotnet add package WindowsAppClassifier.Online --version 1.2.1 --source https://api.nuget.org/v3/index.json
```

For a source checkout, add a project reference to [WindowsAppClassifier.csproj](https://github.com/i218/WindowsAppClassifier/blob/main/src/WindowsAppClassifier/WindowsAppClassifier.csproj). Use the [C# SDK guide](https://github.com/i218/WindowsAppClassifier/wiki/CSharp-SDK) to capture an initial snapshot or subscribe to changes.

## Run the source example

From the checkout root on Windows with the .NET 10 SDK installed:

```powershell
$env:DOTNET_CLI_TELEMETRY_OPTOUT = '1'
dotnet run --project examples/DirectIntegration
```

The console example starts the monitor in its current Windows session and exits on Ctrl+C. Build-time dependency restore may contact configured NuGet sources. Process monitoring uses local data.

## Install the optional HTTP API

Download the Offline or Online API ZIP from the [API 1.2.1 GitHub release](https://github.com/i218/WindowsAppClassifier/releases/tag/api-v1.2.1) and follow the [Local HTTP API](https://github.com/i218/WindowsAppClassifier/wiki/Local-HTTP-API) guide.

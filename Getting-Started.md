# Getting started

WindowsAppClassifier is a C#/.NET SDK for Windows. Target `net10.0-windows` in a C# host. The separate HTTP API requires ASP.NET Core Runtime 10 on Windows when running a release ZIP.

## Install a release package

Download the SDK `.nupkg` from [GitHub Releases](https://github.com/i218/WindowsAppClassifier/releases) into a local feed directory. The package is distributed through GitHub Releases.

```powershell
$feed = Read-Host 'Folder containing the downloaded .nupkg'
dotnet add package WindowsAppClassifier --version 1.0.0 --source $feed
```

Keep the feed available for subsequent restores. For a source checkout, add a project reference to [WindowsAppClassifier.csproj](https://github.com/i218/WindowsAppClassifier/blob/main/src/WindowsAppClassifier/WindowsAppClassifier.csproj). See the [C# SDK guide](https://github.com/i218/WindowsAppClassifier/wiki/CSharp-SDK) for the appropriate code sample.

## Run the source example

From the checkout root on Windows with the .NET 10 SDK installed:

```powershell
$env:DOTNET_CLI_TELEMETRY_OPTOUT = '1'
dotnet run --project examples/DirectIntegration
```

The console example starts the monitor in its current Windows session and exits on Ctrl+C. Build-time dependency restore may contact configured NuGet sources. The running monitor makes no outbound requests.

To use the release ZIP with a local service, follow the [Local HTTP API](https://github.com/i218/WindowsAppClassifier/wiki/Local-HTTP-API) guide.

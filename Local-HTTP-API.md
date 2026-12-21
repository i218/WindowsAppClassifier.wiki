# Local HTTP API

Use the optional API for a client running on the same machine. Install ASP.NET Core Runtime 10, extract the Offline or Online API ZIP from the [v1.2.0 release](https://github.com/i218/WindowsAppClassifier/releases/tag/v1.2.0), and open PowerShell in that directory. Start it in the Windows session you want to observe.

```powershell
$env:WAC_API_ENABLED = '1'
$env:WAC_API_PORT = Read-Host 'Available local port'
$env:WAC_API_TOKEN = [Convert]::ToHexString([Security.Cryptography.RandomNumberGenerator]::GetBytes(32))
$env:WAC_DIAGNOSTICS_ENABLED = '0'
dotnet .\WindowsAppClassifier.Api.dll
```

A source checkout can use `dotnet run --project src/WindowsAppClassifier.Api --no-launch-profile` with the same environment.

| Variable | Meaning |
| --- | --- |
| `WAC_API_ENABLED` | Set to `1` to start the API. |
| `WAC_API_PORT` | Required explicit TCP port. The server binds `127.0.0.1`. |
| `WAC_API_TOKEN` | Required 64 hexadecimal characters. Requests must send the exact value as a bearer token. |
| `WAC_RULES_FILE` | Optional absolute path to a local custom rule JSON file. |
| `WAC_CATALOG_FILE` | Optional absolute path to a local replacement catalog. |
| `WAC_GITHUB_CATALOG_ENABLED` | Online ZIP only. Set to `1` to fetch the manually reviewed rules from GitHub once at startup. `WAC_CATALOG_FILE` takes precedence. If the fetch fails, the generated catalog remains available. |
| `WAC_NVIDIA_PROFILES_ENABLED` | Optional. Set to `1` to expose matching predefined NVIDIA driver profiles. |
| `WAC_MINECRAFT_JAVA_ENABLED` | Optional. Set to `1` to check Java launch targets locally for Minecraft client evidence. |
| `WAC_DIAGNOSTICS_ENABLED` | Set to `0` to force diagnostics off. See [Privacy and Diagnostics](https://github.com/i218/WindowsAppClassifier/wiki/Privacy-and-Diagnostics) for deployment settings. |

## Read the current state

Supply the port and token to the client through protected configuration. The example stores the response in memory.

```powershell
$baseUrl = "http://127.0.0.1:$env:WAC_API_PORT"
$headers = @{ Authorization = "Bearer $env:WAC_API_TOKEN" }
$snapshot = Invoke-RestMethod "$baseUrl/v1/snapshot" -Headers $headers -NoProxy
```

| Endpoint | Successful response |
| --- | --- |
| `GET /v1/snapshot` | A JSON snapshot containing `observedAtUtc` and `apps`. It returns `503` until the first successful scan. |
| `GET /v1/events` | A server-sent event stream. It starts with `snapshot`, then sends `change` events whose JSON data includes the current snapshot and changes. |

For events in a native HTTP client, stream the response body rather than waiting for it to finish. Reconnect with a fresh request to obtain a new initial snapshot. Replace local state from that snapshot before applying later changes. The stream has no replay.

The server checks the remote address and `Host` header, rejects requests with `Origin`, and disables request logging and response caching. Use `127.0.0.1` literally. Keep the token private, avoid proxying the port, and restart the API to rotate the token.

The API exposes application snapshots and changes. The optional OBS and WASAPI readers are available through the [C# SDK](https://github.com/i218/WindowsAppClassifier/wiki/Activity-Status).

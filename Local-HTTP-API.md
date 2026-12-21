# Local HTTP API

Use the optional API for a client running on the same machine. Install ASP.NET Core Runtime 10, extract the Offline or Online API ZIP from the [API 1.2.1 GitHub release](https://github.com/i218/WindowsAppClassifier/releases/tag/api-v1.2.1), and open PowerShell in that directory. Start it in the Windows session you want to observe. Both ZIPs support the optional OBS route.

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

## Read OBS status

Set `WAC_OBS_ENABLED=1` before starting the API to expose `GET /v1/activity/obs`. It is off by default. Use an existing OBS WebSocket v5 server on the same machine.

| Variable | Meaning |
| --- | --- |
| `WAC_OBS_ENABLED` | Set to `1` to register the route. Unset or `0` leaves it unavailable and an authenticated request returns `404`. |
| `WAC_OBS_ENDPOINT` | Optional literal IPv4 or IPv6 loopback `ws` URI. Defaults to `ws://127.0.0.1:4455`. Invalid or non-loopback endpoints fail API startup when OBS is enabled. |
| `WAC_OBS_PASSWORD` | Existing OBS WebSocket password, if authentication is enabled. Supply it through protected runtime configuration. |
| `WAC_OBS_SOURCE` | Optional OBS source name for the source activity field. |

The OBS route uses the same bearer token and loopback restrictions as the snapshot route. Reuse `$baseUrl` and `$headers` from the earlier example.

```powershell
$obs = Invoke-RestMethod "$baseUrl/v1/activity/obs" -Headers $headers -NoProxy
```

The response includes `observedAtUtc`, `recording`, `recordingPaused`, `streaming`, and `sourceActive`. Status values are `Active`, `Inactive`, `Unknown`, or `Unsupported`. An unavailable OBS server leaves output states `Unknown`. Without a configured source, `sourceActive` is `Unsupported`. A source can be active in the OBS composition independently of recording or streaming.

The API reads status on demand over loopback, shares one OBS connection at a time, and reuses the result for up to one second. An OBS read has a five-second deadline. It does not control OBS outputs or read screen or audio content. The [C# activity readers](https://github.com/i218/WindowsAppClassifier/wiki/Activity-Status) also expose WASAPI capture-session status to in-process hosts.

# Troubleshooting

| Symptom | What to check |
| --- | --- |
| API exits immediately | Set `WAC_API_ENABLED=1`. Use an available port and a 64-character hexadecimal `WAC_API_TOKEN`. Check the .NET runtime and optional file settings. |
| HTTP 401 | Check the exact token and the `Authorization: Bearer …` header. |
| HTTP 403 | Use `127.0.0.1` with the configured port, a native client, and no `Origin` header or proxy. |
| HTTP 503 or empty `Current` | Wait for the first successful scan. Confirm that the monitor is running in the intended Windows session. |
| A C# subscription never receives an update | Use `ObserveAsync` from main, or start a scan with `RunAsync` before using `WatchAsync`. |
| The SDK reports an active scan already running | Keep one scan owner per monitor. Use extra `WatchAsync` subscriptions instead of starting more scan loops. |
| An app stays `Unknown` | Verify its actual EXE name and version resources. Add a narrowly matched custom rule if needed. |
| A helper and main application appear separately | Deduplication uses the full executable path where available. Different binaries remain separate records. |
| Diagnostics are missing | Check the configured recipient public key, local directory access, and `DiagnosticWriteFailed`. |

Monitoring is limited to the observer's Windows session. Run it in the target desktop session instead of a separate service session. Limited process-query privileges are sufficient for normal operation. Windows can withhold paths for some processes.

The monitor does not read process memory, command lines, window titles, keyboard input, or screen content. It cannot infer the focused application or identify a game solely from a generic launcher. Executable names and metadata can be spoofed, so classifications are unsuitable for authorization.

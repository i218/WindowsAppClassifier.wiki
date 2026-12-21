# Activity status

Both v1.2.0 C# packages include optional, read-only status readers. The host calls them independently of application classification and chooses when to refresh. Creating a reader does not start monitoring or change settings.

| State | Meaning |
| --- | --- |
| `Active` | The provider reports activity for this signal. |
| `Inactive` | The provider explicitly reports inactivity for this signal. |
| `Unknown` | Evidence is missing, invalid, or ambiguous. |
| `Unsupported` | The signal is unavailable by design, such as OBS source activity without a configured source. |

## OBS Studio

Use an existing OBS WebSocket v5 server with a literal loopback `ws` address. Supply the existing password through trusted runtime configuration if authentication is enabled. The optional source name must be the name configured in OBS.

```csharp
using WindowsAppClassifier;

var reader = new ObsStatusReader(
    new Uri("ws://127.0.0.1:4455"), obsPassword, sourceName: "Gameplay");
var status = await reader.ReadAsync(stoppingToken);
```

| Field | Observation |
| --- | --- |
| `Recording` | Recording output activity from `GetRecordStatus`. |
| `RecordingPaused` | Recording output pause from `GetRecordStatus`. |
| `Streaming` | Streaming output activity from `GetStreamStatus`. |
| `SourceActive` | Whether the configured source is active in OBS program output, from `GetSourceActive`. |

Each read uses one connection with a five-second deadline. An unreachable endpoint or a rejected request can yield `Unknown`. Source activity describes the OBS composition. The reader does not inspect captured content or control outputs.

## Windows audio capture sessions (WASAPI)

Supply the positive Windows process ID known by the host. The opaque application ID in a classifier snapshot cannot be used as a process ID.

```csharp
using WindowsAppClassifier;

var reader = new WasapiCaptureStatusReader();
var capture = await reader.ReadAsync(processId, stoppingToken);
```

The reader queries Core Audio session metadata on active capture endpoints. An active session with an unambiguous owner can yield `Active`, and an explicitly inactive attributable session can yield `Inactive`. Missing sessions, incomplete observations, and ambiguous ownership yield `Unknown`. No audio stream is opened and the result contains no device identifiers.

Treat this as capture-session evidence for the supplied process. A microphone test can have an active session, and the signal does not report a Discord voice channel, call, in-app mute, or push-to-talk state. Browser or shared sessions may lack a single attributable owner.

For the underlying contracts, see the [OBS WebSocket v5 protocol](https://github.com/obsproject/obs-websocket/blob/master/docs/generated/protocol.md) and [Microsoft's audio session process attribution documentation](https://learn.microsoft.com/en-us/windows/win32/api/audiopolicy/nf-audiopolicy-iaudiosessioncontrol2-getprocessid).

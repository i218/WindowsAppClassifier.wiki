# Privacy and diagnostics

The process monitor keeps the state needed for live snapshots and changes. It collects no telemetry, activity history, or usage metrics. Monitoring uses local data. Snapshots omit process IDs, executable paths, launch arguments, and raw version resources. A Windows session's application names and categories can still reveal activity. Connected services are responsible for handling and retaining the data they receive.

The Online edition can make one HTTPS GET per explicit catalog load to a fixed public GitHub URL. The request carries no process or activity data. GitHub can see standard connection metadata, such as the client IP. Downloaded rules are kept in memory.

The optional Minecraft Java detector briefly reads the command line of Java processes in the monitored Windows session. It checks the client entry point, clears its argument buffers, and retains only a classification match. Command lines can contain sign-in data. They are never exposed in snapshots, written to diagnostics, or sent over the network.

The optional [activity readers](https://github.com/i218/WindowsAppClassifier/wiki/Activity-Status) are also host-controlled. OBS reads status over a configured loopback WebSocket. WASAPI queries local Windows capture-session metadata for a host-supplied process ID. The readers return state without recording audio or video, reading audio levels, or writing diagnostics. Supply any OBS password through trusted runtime configuration.

## Optional diagnostic recording

Diagnostics are off by default. When enabled, the monitor records only scan availability codes and UTC timestamps. It omits process details, paths, exception text, tokens, and requests.

- In C#, pass `new EncryptedDiagnostics(existingLocalDirectory, publicKeyPem)` in the monitor's `diagnostics` parameter. Omit it to disable recording.
- For the API, set `WAC_DIAGNOSTICS_ENABLED=1` along with `WAC_DIAGNOSTICS_DIR` and `WAC_DIAGNOSTICS_PUBLIC_KEY_PEM`. The directory/key pair alone also enables recording for existing deployments. The value `0` disables recording even when the pair is set. Restart the API after configuration changes.
- Supply one RSA SPKI `PUBLIC KEY` PEM block of at least 2048 bits through trusted deployment configuration. Keep the private key separately with the authorized deployment owner. Use a dedicated directory on a fixed local drive with restricted access and no cloud sync.

Each record uses a fresh AES-256-GCM key wrapped with RSA-OAEP-SHA256. The version 1 JSON envelope has `version`, `keyId`, `wrappedKey`, `nonce`, `tag`, and `ciphertext`. The key ID is uppercase SHA-256 of the DER SPKI. The last four fields are Base64. The authenticated associated data are the UTF-8 bytes of `WindowsAppClassifier.Diagnostics.v1`. An authorized reader verifies the tag and then reads the plaintext `atUtc` and `code` fields. The writer has no plaintext fallback and limits each instance to 128 attempts. `DiagnosticWriteFailed` reports failure or limit exhaustion. The operator sets retention.

## Threat model

Encryption protects saved contents while the private key remains private. The directory's file count, sizes, and timestamps remain visible to those with access. Anyone with the public key can create an envelope, so it does not authenticate the writer. Protect the configured public key against replacement. A compromised OS or process can read memory or localhost traffic. The API assumes a trusted local machine.

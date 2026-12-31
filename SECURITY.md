# Security Policy

## Supported Versions

| Version | Supported | Notes |
| :--- | :--- | :--- |
| `1.0.9` | Yes | Current production release (native alarm, re-enforcer & telemetry fixes) |
| `1.0.8` | Security fixes only | Persistent root shell & audit fixes |
| `< 1.0.8` | No | Please upgrade to `v1.0.9` |

## Security Architecture

PowerGyan keeps privileges minimal:

1. `AndroidManifest.xml` declares no `INTERNET` permission and no `ACCESS_NETWORK_STATE`, so the app cannot send battery history or device identifiers over the network.
2. When optional root access (Magisk, KernelSU, or APatch) is granted for Smart Charge, control file paths must match `/(sys|proc)/[A-Za-z0-9_./,:-]+` and written values must match `[A-Za-z0-9_.-]+( [A-Za-z0-9_.-]+)?`. Arbitrary shell commands and pipes are rejected before reaching `su`. On non-rooted devices, PowerGyan checks for `su` binary presence and caches negative results so no background `su` spawning occurs.
3. Stopping Smart Charge, unplugging, disabling the service, or rebooting the device restores default kernel charging behavior (`/sys/` and `/proc/` nodes reset automatically on reboot).
4. All 24-hour battery history (SQLite) and preferences (DataStore) stay inside private app storage unless exported by the user.

## Reporting a Vulnerability

If you find a security issue (such as command injection via custom control paths, intent spoofing, or privilege escalation), please do not open a public GitHub issue.

Email [ritikthakur22in@gmail.com](mailto:ritikthakur22in@gmail.com) with subject `[PowerGyan Security] <brief description>`, and include your Android version, device model, app version, and reproduction steps.

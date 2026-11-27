# Security Policy

## Supported Versions

| Version | Supported | Notes |
| :--- | :--- | :--- |
| `1.0.7` | Yes | Current production release (Pixel/120Hz thermal & non-root fixes) |
| `1.0.6` | Security fixes only | Xiaomi/HyperOS hold-state & debounce fix |
| `< 1.0.6` | No | Please upgrade to `v1.0.7` |

---

## Security Architecture

PowerGyan is designed with strict least-privilege boundaries:

1. **Zero Network Access**: `AndroidManifest.xml` declares **no `INTERNET` permission** and no `ACCESS_NETWORK_STATE`. It is impossible for the app to exfiltrate telemetry, battery history, or device identifiers.
2. **Strict Root Command Validation**: When optional root access (Magisk / KernelSU / APatch) is granted for Smart Charge:
   - Control file paths must strictly match `/(sys|proc)/[A-Za-z0-9_./,:-]+`.
   - Values written to kernel nodes must strictly match `[A-Za-z0-9_.-]+( [A-Za-z0-9_.-]+)?`.
   - Arbitrary shell commands, pipes, or user-injected strings are rejected before reaching `su`.
   - On non-rooted devices, PowerGyan checks for `su` binary presence and caches negative results so no background root-spawning occurs.
3. **Fail-Safe Charging Recovery**: Stopping Smart Charge, unplugging, disabling the service, or rebooting the device always restores default kernel charging behavior (`/sys/` and `/proc/` nodes reset automatically on reboot).
4. **Local-Only Storage**: All 24-hour battery history (SQLite) and preferences (DataStore) stay inside private app storage unless explicitly exported by the user.

---

## Reporting a Vulnerability

If you discover a security vulnerability (for example, command injection via custom control paths, intent spoofing, or privilege escalation), please **do not** open a public GitHub issue.

Report it privately via email:
- **Email**: [ritikthakur22in@gmail.com](mailto:ritikthakur22in@gmail.com)
- **Subject**: `[PowerGyan Security] <brief description>`

Include Android version, device model, app version, and reproduction steps. You will receive a response within 72 hours.

<div align="center">

<img src="docs/images/powergyan-feature-graphic.jpeg" width="100%" alt="PowerGyan charge limiter and battery analytics banner" />

<p><strong>PowerGyan - Charge Limiter &amp; Battery Analytics [Root]</strong></p>

<img src="https://img.shields.io/badge/Android-10%2B-3689E8?style=flat-square&logo=android&logoColor=white" alt="Android 10+" />
<img src="https://img.shields.io/badge/Kotlin-1.9.22-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" />
<img src="https://img.shields.io/badge/Jetpack%20Compose-Material%203-3689E8?style=flat-square&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose Material 3" />
<img src="https://img.shields.io/badge/API-29%2B-00A889?style=flat-square&logo=android" alt="API 29+" />
<img src="https://img.shields.io/badge/Version-v1.0.7-10B981?style=flat-square" alt="Version v1.0.7" />

<br /><br />
<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=16&duration=2600&pause=700&color=3689E8&center=true&vCenter=true&width=540&lines=Live+battery+telemetry;Readable+by+design;Root+charge+control+when+verified;Widgets+and+local+alerts." alt="Animated feature list" />

</div>

PowerGyan is an Android battery dashboard for users who want clear battery information, local alerts, widgets, and optional capability-based charge control. Standard battery information works without root or internet access.

## App preview

This is the interface included in the `v1.0.7` APK.

Play Console icon: [powergyan-app-icon.png](docs/images/powergyan-app-icon.png)  
Play Console feature graphic: [powergyan-feature-graphic.jpeg](docs/images/powergyan-feature-graphic.jpeg)

<div align="center">
<table>
<tr>
<td align="center"><img src="docs/screenshots/01-home-insights.jpeg" alt="PowerGyan Real-Time Battery and Charging Insights" width="260" /><br /><sub><b>Live Telemetry &amp; Home</b></sub></td>
<td align="center"><img src="docs/screenshots/02-battery-analytics.jpeg" alt="PowerGyan Deep Battery Analytics" width="260" /><br /><sub><b>Deep Battery Analytics</b></sub></td>
<td align="center"><img src="docs/screenshots/03-charge-control.jpeg" alt="PowerGyan Smart Charge Control" width="260" /><br /><sub><b>Smart Charge Control</b></sub></td>
</tr>
<tr>
<td align="center"><img src="docs/screenshots/04-dark-mode-telemetry.jpeg" alt="PowerGyan Dark Mode and Live Telemetry" width="260" /><br /><sub><b>Dark Mode &amp; Telemetry</b></sub></td>
<td align="center"><img src="docs/screenshots/05-preferences-themes.jpeg" alt="PowerGyan Preferences, Themes, and CSV Export" width="260" /><br /><sub><b>Themes &amp; CSV Export</b></sub></td>
<td align="center"><img src="docs/screenshots/06-complete-command.jpeg" alt="PowerGyan Complete Battery Command" width="260" /><br /><sub><b>Complete Battery Command</b></sub></td>
</tr>
</table>
</div>

## Features

**Works on any phone**
- Live battery percentage, status, power (W), temperature, voltage, current and charge cycles where the phone reports them.
- 24-hour battery graph, charging-speed chart (power at each battery level) and time-to-full estimate.
- Battery wear: estimated capacity compared with the design capacity.
- Screen-on vs screen-off drain rate since you last unplugged.
- Charge alarm at a chosen level and at 100%, low-battery warning, and plug/unplug sounds (system sounds or your own files).
- Home-screen widget with level, status and a 24-hour line.
- Export battery history as CSV; back up and restore settings to a file.
- Light, dark and system themes with five accent colors.

**With root (Magisk, KernelSU or APatch)**
- Smart Charge: stop charging at a level and start again when it drops.
- Lower stop level on wireless chargers.
- Full by a set time: hold at your limit overnight, then top up to 100% before you wake.
- Pause charging when the battery is hot, with 2°C hysteresis.
- Built-in control files for common Qualcomm, Samsung, Pixel and MediaTek kernels, a manual override, and a **Test charge control** button that checks it works on your phone.
- Quick Settings tile to turn Smart Charge on and off.

## What's new in v1.0.7

- **Cooler on 120Hz & Pixel Phones**: Removed idle continuous frame redraws on the Home and Analytics screens to cut GPU/CPU heat.
- **Lower Background Battery Drain**: Deduplicated foreground notification updates and skipped unnecessary SQLite writes on voltage/temperature micro-ticks.
- **Non-Root Optimization**: Negative-cached root control-file probes and guarded sysfs cycle-count reads so stock phones never spawn repeated `su` checks.
- **Notification Theme Alignment**: Added `values-night` system theme support and applied your chosen accent color to the ongoing monitor notification.

## Architecture & data flow

### Component architecture graph

```mermaid
flowchart LR
    OS["Android BatteryManager & Sysfs"] --> BDS["AndroidBatteryDataSource"]
    DS["SettingsDataStore (DataStore)"] --> VM["HomeViewModel & SettingsViewModel"]
    DS --> BMS["BatteryMonitorService"]
    BDS --> VM
    BDS --> BMS

    VM --> UI["Jetpack Compose UI (Home / Analytics / Control / Settings)"]
    UI --> DB["BatteryHistoryHelper (SQLite 24h)"]

    BMS --> DB
    BMS --> AC["BatteryAlertController & AlarmActivity"]
    BMS --> CS["ChargeSwitch & CapabilityDetector (Root su)"]
    BMS --> WG["BatteryGlanceWidget (Home Widget)"]
    DB --> WG
```

### Smart Charge & thermal decision flowchart

```mermaid
flowchart TD
    A["ACTION_BATTERY_CHANGED / Settings Update"] --> B{"Smart Charge enabled?"}
    B -- No --> R["Restore charging & mark unplugged"]
    B -- Yes --> C{"Plugged in, Holding, or within 3.5s Debounce?"}
    C -- No --> R
    C -- Yes --> D{"Temp >= MaxTempC (or cooling within 2C)?"}
    D -- Yes --> H["Pause charging (forHeat = true)"]
    D -- No --> E{"Level >= Stop Limit?"}
    E -- Yes --> S["Disable charging & Latch Holding (isHolding = true)"]
    E -- No --> F{"Level <= Resume Limit?"}
    F -- Yes --> G["Enable charging (Start 3.5s PMIC Debounce)"]
    F -- No --> K{"justPlugged or previous == null?"}
    K -- Yes --> G
    K -- No --> L["Keep previous decision (Hold steady between limits)"]
```

## How to use

### Smart Charge (root)
1. Grant PowerGyan root access in your root manager.
2. Open **Control**, turn on **Smart Charge** and set the stop and start-again levels.
3. While charging, tap **Test charge control** to confirm your phone's control file works.
4. Plugging in between the two levels always charges up to the stop level.

### Alarms (no root)
1. Open **Control** and turn on **Battery alarms**.
2. Pick the level to ring at, an optional low-battery warning, and sounds.
3. The charge alarm shows full screen, even on the lock screen, until you tap **Stop alarm**.

## Charge control safety

Charge control depends on your phone's kernel and isn't universal. Values are validated before they reach `su`. PowerGyan turns charging back on when you unplug, turn off Smart Charge, or the monitor stops. If charging ever stays off (for example after a force stop), restarting the phone restores it.

## Under the hood: The Xiaomi / HyperOS charge loop & hardware resilience

### The problem in plain English (for everyone)
Imagine setting your charging limit to stop at **90%** and only resume when the battery drops to **87%** (a 3% rest gap to protect battery health).

On certain devices—most notably **Xiaomi phones running MIUI or HyperOS**—users encountered an unexpected cycling loop:
1. The phone charged up to **90%** and stopped.
2. A split-second later, the battery reading naturally settled to **89%**.
3. Instead of waiting patiently until 87%, the phone **instantly started charging again** right at 89%!
4. It charged back to 90%, disconnected, dropped to 89%, reconnected, and repeated this cycle endlessly.

#### Why did this happen?
When PowerGyan tells a phone to stop charging, it switches off the phone's internal power gate (`input_suspend = 1`). 

On Xiaomi and several Qualcomm/MediaTek devices, cutting power at the chip level makes the Android system think: *"Wait, power just vanished! The user must have physically yanked the charging cable out of the wall!"*

Android immediately broadcasted an "UNPLUGGED" intent. PowerGyan's safety fallback heard this and thought: *"Oh, the user unplugged the phone. Let me reset the charging switch back to normal so they can charge next time."* 

Because the cable was **actually still plugged into the wall**, restoring the switch caused charging current to rush right back in! The phone woke up, saw 89%, assumed a brand-new plug-in session had just started, and charged right away.

---

### The technical root cause (for engineers & coders)

```
[ Battery hits 90% ]
         │
         ▼
[ Write input_suspend = 1 ] ────────► PMIC cuts VBUS line
                                              │
                                              ▼
[ Android BatteryService fires EXTRA_PLUGGED = 0 ]
         │
         ▼
[ Service sees plugged == NONE ] ───► Triggers restoreCharging() (Safety Fallback)
                                              │
                                              ▼
                                      [ input_suspend = 0 ]
                                      [ lastDecision = null ]
                                      [ justPlugged = true ]
                                              │
                                              ▼
[ Load voltage settles to 89% ] ────► decideCharging(89%, justPlugged=true)
                                              │
                                              ▼
                                    Returns ChargeDecision(charge=true)
                                              │
                                              ▼
                              [ Loop Repeats Endlessly ]
```

1. **Kernel Sysfs Interaction**: On Xiaomi / HyperOS / MediaTek / Qualcomm devices, the standard charging switch is `/sys/class/power_supply/battery/input_suspend` (or `/proc/mtk_battery_cmd/en_power_path`). Setting it to `1` suspends input at the hardware PMIC level.
2. **Framework Misinterpretation**: The Android kernel battery driver reports `charger offline` / `VBUS 0V`. Android framework's `BatteryService` broadcasts `Intent.ACTION_BATTERY_CHANGED` with `BatteryManager.EXTRA_PLUGGED = 0` (`PluggedState.NONE`).
3. **The Hysteresis Invalidation Flaw**:
   In older versions, the background service evaluated:
   ```kotlin
   val pluggedIn = snapshot.plugged != PluggedState.NONE
   if (!pluggedIn || !config.enabled) {
       restoreCharging() // reset input_suspend = 0 and lastDecision = null
       justPlugged = true
   }
   ```
   The fake disconnect immediately wiped the memory of previous decisions (`lastDecision = null`) and marked `justPlugged = true`.
4. **The Voltage Rebound & Fast-Charge Branch**:
   When charging current is cut under load, terminal battery voltage naturally dips ~1% (e.g. 90% -> 89%). When the OS re-detected the charger after `restoreCharging()`, `decideCharging` saw `justPlugged == true`, overriding the hysteresis threshold and forcing an immediate restart at 89%.

---

### Reverse-engineering industry benchmarks (`Battery Charge Limit`)

To design an airtight solution, we reverse-engineered the industry standard root charging tool **Battery Charge Limit (`com.slash.batterychargelimit`)** by decompiling its production APK (`jadx`):

1. **State Machine Holding (`chargedToLimit`)**:
   In BCL's `BatteryReceiver.java`, once the limit is hit, `chargedToLimit` is latched to `true`. While `chargedToLimit` is active, BCL **never** re-enables charging as long as `level >= rechargePercentage`. Battery dips to 89% or 88% are completely ignored.
2. **Debounce Suppression Window (`isChangePending`)**:
   In `PowerConnectionReceiver.java` and `SharedMethods.java`:
   ```java
   if (SharedMethods.isChangePending(3000L)) {
       if (action.equals("ACTION_POWER_DISCONNECTED")) {
           Log.d("Power State", "ACTION_POWER_DISCONNECTED ignored");
           return;
       }
   }
   ```
   Any disconnect event occurring within 3000 ms of a charging state transition is identified as a PMIC hardware echo and discarded.
3. **Unplug Verification Timing**:
   BCL only verifies unplug (`stopIfUnplugged()`) when charging is **ON** (`CHARGE_FULL` or `CHARGE_REFRESH`), because when input is suspended, PMIC presence is masked by the OS.

---

### The PowerGyan Solution

We implemented an elegant, minimal-diff state machine in `BatteryMonitorService.kt`:

```kotlin
// 1. Identify holding state between the stop limit and the lower resume limit
val limits = config.limitsFor(if (snapshot.plugged != PluggedState.NONE) snapshot.plugged else lastPluggedState, minuteOfDay)
val isHolding = lastDecision?.charge == false && snapshot.percentage > limits.second

// 2. Suppress PMIC switch transient echoes for 3.5 seconds
val isDebouncing = System.currentTimeMillis() - lastSwitchTimestamp < 3500L

// 3. Keep connection session alive if holding or debouncing
val pluggedIn = snapshot.plugged != PluggedState.NONE || isHolding || isDebouncing
```

#### How it works in practice:
- **During the Hold (90% down to 87%)**: Even though Android broadcasts `plugged = 0`, `isHolding` keeps the session locked. `restoreCharging()` is forbidden from running. The persistent status bar notification clearly displays:  
  `"Holding at 90%. Charging starts again at 87%."`
- **At the Resume Threshold (87%)**: `isHolding` unlocks, and `enforceSmartCharge` safely re-enables charging (`input_suspend = 0`).
  - **If the cable is still plugged in**: Android detects active power (`plugged != NONE`), and the phone smoothly charges back up to 90%.
  - **If the user physically unplugged during the hold**: With charging enabled, Android confirms no current is flowing (`plugged == NONE`). After the 3.5s grace period, the session cleanly resets for the next time the phone is plugged in.
- **Across Reboots & Service Restarts**: If the service restarts while holding at 89%, it inspects `/sys/class/power_supply/battery/input_suspend`. Seeing it already suspended, it seamlessly recovers the holding state without glitching.

## Privacy, security & permissions

PowerGyan has no internet permission, no ads, no analytics and no accounts. Battery history and settings stay on the phone. It uses notification, boot, foreground-service and full-screen-alarm permissions for monitoring and alarms, and optional root only to switch charging. It doesn't request location, contacts, camera, microphone or accessibility access.

- Read the full [Privacy Policy](PRIVACY.md)
- Read the [Security Policy](SECURITY.md) & root input-validation model
- View full release history in [CHANGELOG.md](CHANGELOG.md)

## App info & repository structure

Application ID: `com.crdy.powergyan`  
Version: `1.0.7` (Version Code: 7)  
Minimum Android version: Android 10 (API 29)  
Target Android version: Android 16 (API 36)

This public repository hosts PowerGyan's **documentation, store assets, architecture diagrams, security/privacy policies, issue tracker, and signed APK releases**. The proprietary application source code is maintained separately in a private repository.

```text
powergyan/
├── .github/ISSUE_TEMPLATE/               # Bug report & feature request forms
├── docs/
│   ├── images/                           # Play Console icon & feature graphic
│   └── screenshots/                      # Store listing screenshots (01–06)
├── fastlane/metadata/android/en-US/      # Play Store metadata (title, short description, icon)
├── CHANGELOG.md                          # Full release history (v1.0.0 – v1.0.7)
├── LICENSE                               # End-User Binary & Documentation License
├── PRIVACY.md                            # Offline-first Privacy Policy
├── README.md                             # Overview, diagrams, deep dive & compatibility
└── SECURITY.md                           # Vulnerability disclosure & root safety guarantees
```

## Releases

Download the latest signed APK (or browse all versions `v1.0.0` – `v1.0.7`):

- [Download PowerGyan v1.0.7 (Latest)](https://github.com/ritikthakur22/powergyan/releases/tag/v1.0.7)
- [All Releases](https://github.com/ritikthakur22/powergyan/releases)

## License

**Proprietary End-User Binary & Documentation License — All Rights Reserved**

You are free to download, install, and use official compiled `.apk` releases on your personal Android devices. You may **NOT** decompile, modify, redistribute, repackage, or commercially exploit any binary or brand asset. See [LICENSE](LICENSE) for full terms.

## Support

- Email: [ritikthakur22in@gmail.com](mailto:ritikthakur22in@gmail.com)
- GitHub: [github.com/ritikthakur22](https://github.com/ritikthakur22)

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0B1A2A&height=100&section=footer&animation=twinkling" width="100%" alt="Animated footer" />
</div>

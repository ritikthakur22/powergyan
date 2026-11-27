# Changelog

All notable releases of **PowerGyan** (`com.crdy.powergyan`).

## [1.0.7] — Play Store Production & Thermal Optimization
- **120Hz / Pixel Thermal Fix**: Removed continuous `rememberInfiniteTransition` background redraws on Home and Analytics screens to cut idle GPU/CPU heat.
- **Lower Background Battery Drain**: Deduplicated `NotificationManager.notify()` updates and skipped SQLite database opens when battery level and charging state haven't changed.
- **Non-Root Optimization**: Negative-cached `ChargeSwitch.detect()` and guarded `su` cycle-count checks so stock devices never spawn repeated `su` processes.
- **Notification Theme Fix**: Added `values-night/themes.xml` (`Theme.DeviceDefault.NoActionBar`) and applied your selected accent color to the ongoing monitor notification.

## [1.0.6] — Xiaomi / HyperOS Charge Loop Fix
- **Holding State Persistence**: Prevented immediate charging restarts when `input_suspend = 1` triggers a transient PMIC disconnect broadcast on MIUI / HyperOS.
- **3.5s Switch Debounce**: Ignored transient framework disconnect intents right after toggling kernel switches.
- **Reboot / Restart Recovery**: Automatically recovers holding state if the kernel switch is already suspended.
- **Clearer Notification**: Ongoing notification explicitly shows `"Holding at X%. Charging starts again at Y%."` instead of `"On battery"`.

## [1.0.5] — UI/UX Polish & Multi-Source Pause Verification
- Elevated hero cards, hardware battery silhouette, and gradient 24-hour curve graph.
- Multi-source verification for the **Test charge control** button (sysfs + kernel status + Android status).

## [1.0.4] — Clean Offline & Quick Settings Tile
- Removed all ads and billing dependencies (100% free & offline).
- Added **Smart Charge** Quick Settings tile and updated PowerGyan launcher icon & branding.

## [1.0.3] — UI & Analytics Expansion
- Added 24-hour charge history graph, charging speed curve, screen-on/off drain tracker, Glance home widget, CSV export, and JSON settings backup/restore.

## [1.0.2] — Android 16 Support
- Updated `targetSdk` and `compileSdk` to API 36 (Android 16) with full-screen charge alarm support.

## [1.0.0 – 1.0.1] — Initial PowerGyan Release
- Live battery telemetry (percentage, wattage, voltage, current, temperature), custom alarms, and root Smart Charge control.

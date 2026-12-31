# Changelog

Release history for **PowerGyan** (`com.crdy.powergyan`).

## [1.0.9] Native charge alarm, re-enforcer & telemetry fixes
- Upgraded charge alarm to behave like a native clock alarm: `USAGE_ALARM` audio, audio focus ducking, repeating vibration, silent notification channel (`battery_alarm_ring_v2`), `Stop alarm` action button, 2-minute auto-stop timeout, and `FLAG_KEEP_SCREEN_ON` + `%` display on `AlarmActivity`.
- Added Android 14+ lock-screen alarm permission check (`canUseFullScreenIntent()`) under **Control > Battery alarms**.
- Added bounded `enforce_charge_limit` re-enforcer (up to 4 backoff retries on the shared root shell) if a kernel daemon re-enables charging mid-hold.
- Persists auto-detected control file paths after a verified write, and reads `cycle_count` once through the shared shell when Smart Charge is enabled.
- Added `designCapacityMah` fallback for `Time to 100%` when `charge_counter` is 0, and clarified paused/health status messages.

## [1.0.8] Persistent root shell, battery & audit fixes
- Reused a single persistent `su` shell session in `ChargeSwitch` and skipped unchanged charging checks in `BatteryMonitorService`, stopping repeated root toasts and background wakeups.
- Fixed negative-cache lockout so Smart Charge detects control files after root is granted late, and stopped retry loops when root is revoked.
- Silenced stderr noise on sysfs reads/writes and removed `su` from `cycle_count` fallback reads.
- Added MediaTek `/proc/` path and spaced-value support in manual control settings.
- Reduced SQLite and `SharedPreferences` churn on Home, Analytics, and alert updates, and matched the lock-screen alarm screen to your app theme and accent color.

## [1.0.7] Play Store production & thermal optimization
- Removed continuous `rememberInfiniteTransition` background redraws on Home and Analytics screens to cut idle GPU/CPU heat on 120Hz and Pixel phones.
- Deduplicated `NotificationManager.notify()` updates and skipped SQLite opens when battery level and charging state haven't changed.
- Negative-cached `ChargeSwitch.detect()` and guarded `su` cycle-count checks so stock devices never spawn repeated `su` processes.
- Added `values-night/themes.xml` (`Theme.DeviceDefault.NoActionBar`) and applied the selected accent color to the ongoing monitor notification.

## [1.0.6] Xiaomi / HyperOS charge loop fix
- Added holding state persistence so `input_suspend = 1` does not restart charging right away when MIUI or HyperOS sends a transient disconnect broadcast.
- Added a 3.5s switch debounce to ignore transient framework disconnect intents right after toggling kernel switches.
- Added holding state recovery if the service restarts while the kernel switch is already suspended.
- Updated the ongoing notification to show `"Holding at X%. Charging starts again at Y%."` instead of `"On battery"`.

## [1.0.5] UI polish & multi-source pause verification
- Added elevated hero cards, hardware battery silhouette, and gradient 24-hour curve graph.
- Added multi-source verification for the **Test charge control** button (sysfs, kernel status, and Android status).

## [1.0.4] Clean offline & Quick Settings tile
- Removed all ads and billing dependencies.
- Added the Smart Charge Quick Settings tile and updated PowerGyan launcher icon and branding.

## [1.0.3] UI & analytics expansion
- Added 24-hour charge history graph, charging speed curve, screen-on/off drain tracker, Glance home widget, CSV export, and JSON settings backup/restore.

## [1.0.2] Android 16 support
- Updated `targetSdk` and `compileSdk` to API 36 (Android 16) with full-screen charge alarm support.

## [1.0.0 to 1.0.1] Initial PowerGyan release
- Added live battery telemetry (percentage, wattage, voltage, current, temperature), custom alarms, and root Smart Charge control.

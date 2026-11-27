# Privacy Policy

**Effective Date:** October 2026  
**Developer:** Ritik Thakur (`com.crdy.powergyan`)

PowerGyan is built to be **100% offline and private**.

## Data Collection
PowerGyan **does not collect, transmit, sell, or share** any personal data, device identifiers, location, analytics, or crash reports.

- **No Internet Permission**: The app does not request `android.permission.INTERNET` and cannot communicate with external servers.
- **No Ads or Trackers**: Zero advertising SDKs, analytics SDKs, or third-party telemetry libraries are included.

## Local Data Storage
All data stays strictly on your device inside private app storage:
- **Battery History**: Up to 24 hours of timestamped battery level, charging state, and wattage stored locally in SQLite.
- **Preferences**: Theme, accent color, alarm thresholds, and Smart Charge settings stored locally via Jetpack DataStore.
- **User Exports**: CSV history exports and JSON settings backups are created only when you explicitly tap Export/Backup and choose a destination via Android's system file picker.

## Permissions Used
- `POST_NOTIFICATIONS`: Show ongoing battery monitor status and low-battery / full-charge alerts.
- `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_SPECIAL_USE`: Keep battery monitoring and Smart Charge active while plugged in.
- `RECEIVE_BOOT_COMPLETED`: Resume monitoring after device restart if you enabled alarms or Smart Charge.
- `USE_FULL_SCREEN_INTENT`: Display the charge alarm on the lock screen when your target percentage is reached.
- **Optional Root (`su`)**: Used solely to read/write kernel charging control files when Smart Charge is enabled.

## Contact
Questions about privacy? Email [ritikthakur22in@gmail.com](mailto:ritikthakur22in@gmail.com).

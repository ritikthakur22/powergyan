# Privacy Policy

Effective Date: October 2026  
Developer: Ritik Thakur (`com.crdy.powergyan`)

PowerGyan is built to work offline.

## Data Collection
PowerGyan does not collect, transmit, sell, or share personal data, device identifiers, location, analytics, or crash reports. The app does not request `android.permission.INTERNET` and includes no ad or analytics SDKs.

## Local Data Storage
All data stays on your device in private app storage. SQLite stores up to 24 hours of timestamped battery level, charging state, and wattage, while Jetpack DataStore stores your theme, accent color, alarm thresholds, and Smart Charge settings. CSV history exports and JSON settings backups are created only when you explicitly tap Export or Backup and pick a destination in Android's file picker.

## Permissions Used
- `POST_NOTIFICATIONS`: Show ongoing battery monitor status and low-battery or full-charge alerts.
- `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_SPECIAL_USE`: Keep battery monitoring and Smart Charge active while plugged in.
- `RECEIVE_BOOT_COMPLETED`: Resume monitoring after device restart if you enabled alarms or Smart Charge.
- `USE_FULL_SCREEN_INTENT`: Display the charge alarm on the lock screen when your target percentage is reached.
- Optional Root (`su`): Used solely to read and write kernel charging control files when Smart Charge is enabled.

## Contact
Questions about privacy? Email [ritikthakur22in@gmail.com](mailto:ritikthakur22in@gmail.com).

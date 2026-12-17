# Security Policy — KAAS v2.0 (React Native)

## Security Architecture
- **100% On-Device Storage**: All transaction ledgers, recurring bills, goals, and receipt metadata persist strictly on-device via `AsyncStorage` and local filesystem snapshots.
- **Zero Network Exposure**: No remote API calls, cloud databases, analytics beacons, or ad SDKs exist in the application binary.
- **Offline ML Kit OCR**: Receipt scanning runs completely offline via `@react-native-ml-kit/text-recognition`.
- **Android Manifest Permissions**: Restricted strictly to `CAMERA`, `POST_NOTIFICATIONS`, and `SCHEDULE_EXACT_ALARM`.

## Reporting Issues
Please report any security concerns privately via email to **rahaman171920@gmail.com**.

## Android Manifest Hardening (17 Dec 2026)
- Configured `android:allowBackup="false"` and `android:usesCleartextTraffic="false"` in `AndroidManifest.xml` to protect offline AsyncStorage ledger entries from ADB backups and unencrypted HTTP traffic.

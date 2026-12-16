# Test results

## 2026-12-16 (v1.1.8+12)
- `flutter analyze --no-pub` (mobile/app): clean (after follow-up unused-field cleanup).
- `flutter test --no-pub` (mobile/app): 91 passed.
- APK verification: package `dev.ytmrs.ytm_mobile`, versionCode 12, versionName 1.1.8, signer SHA-256 `be1a65b50a4a092a1dab0954c32d43d338414d3da5db29b7d70d82cb84f25a57`, ABIs arm64-v8a+x86_64.
- Release assets published (pre-release): universal/arm64-v8a/x86_64 APKs, AAB, SHA256SUMS.
- Emulator in-place update (x86_64 Android 15, ytm-test): 1.1.7+11 -> 1.1.8+12 observed as in-place package update (firstInstallTime preserved, installerPackageName=com.android.packageinstaller). App launched; no FATAL/ANR in logcat.
- Limitation: permission/installer confirmation UI not visually captured in this run; physical-device witnessed flow still required.

## Live Studio
- scrcpy installed (Genymobile.scrcpy winget).
- Emulator started, scrcpy interactive window launched, debug Sonelix Dev installed, `flutter run --debug` attached.
- Auto-reload watcher triggered on `dev_design_overrides.dart` change (dashboard recorded reload timestamp/change). Screenshot captured.

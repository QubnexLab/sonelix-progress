# Development status

Report updated: 2026-12-16 | Source (sonelix): `c0da2ac` (main)

## Repositories (both public, by owner direction)
- Source: https://github.com/QubnexLab/sonelix
- APK distribution / reports: https://github.com/QubnexLab/sonelix-progress

## Releases
- Latest stable (published): v1.1.5+9 (`dev.ytmrs.ytm_mobile`, versionCode 9, arm64-v8a+x86_64). SHA-256: `73de62532adca0a380d2927e2c693c0e795493a15b5c21e969e7d389d0064fcc`. Signer SHA-256: `be1a65b50a4a092a1dab0954c32d43d338414d3da5db29b7d70d82cb84f25a57`.
- Pre-release: v1.1.6+10 (versionCode 10, same package/signer/ABIs). SHA-256: `8b8946986097995b02de41de31a904e1bac133e0e1089a80dea4acc193764fab`.
- Pre-release: v1.1.7+11 (versionCode 11, same package/signer/ABIs). Universal APK SHA-256: `f7c199a11da8ab87484ecf1f2657debf557069a8e4b8574113cad0cef23be9d8`.
- Pre-release (latest): v1.1.8+12 (versionCode 12, same package/signer/ABIs). Universal APK SHA-256: `27f8e18aaa1467e91ca5986c8e2ca2c428a7fd4f12251de6b437eaee71029722`. Artifacts: universal + arm64-v8a + x86_64 APKs, AAB, SHA256SUMS.txt. Source: https://github.com/QubnexLab/sonelix/commit/c0da2ac27c4a85b1a1e1692ed69f99666f1eef89. **Not promoted to stable** (qualification incomplete).

## What changed in 1.1.8
- Updater P0 fix: verified APK download is persisted/reused (no re-download), install-permission handoff can resume, update success is reported only after installed versionCode increases. Native Android methods added for `canInstallPackages`/`openInstallPermissionSettings`.
- Version bump to 1.1.8+12.

## Verification (evidence)
- `flutter analyze --no-pub`: clean (after follow-up unused-field cleanup; published 1.1.8 APK was built from c0da2ac and is functionally unaffected by that warning-only cleanup).
- `flutter test --no-pub`: 91 passed (local run before publish).
- APK verification (local): package `dev.ytmrs.ytm_mobile`, versionCode 12, versionName 1.1.8, signer SHA-256 `be1a65b50a4a092a1dab0954c32d43d338414d3da5db29b7d70d82cb84f25a57`, ABIs arm64-v8a+x86_64 confirmed via aapt/apksigner; SHA-256 recorded.
- Emulator (WHPX, ytm-test, x86_64 Android 15): 1.1.7+11 installed then in-app "Check for updates" performed; package observed updated in place to 1.1.8+12 (firstInstallTime preserved 2026-12-16 13:33:54, lastUpdateTime changed, installerPackageName=com.android.packageinstaller). App launched; no FATAL/ANR observed in logcat. Data-preservation signal: in-place upgrade preserved install identity.
- Limitation: permission/installer confirmation screens were not visually captured during that emulator run due to UI-dump limitations; full manual UI-confirmed flow still required on physical device before stable promotion.

## Live Studio (Windows 8GB, emulator)
- Official scrcpy installed (winget Genymobile.scrcpy). x86_64 compatibility detection fixed in `mobile/scripts/device-check.ps1`.
- Dashboard (`mobile/scripts/dashboard.py`) + HTML control panel: device status/logs, hot reload/restart, screenshot capture, design-token apply + hot reload, undo/reset, git diff, auto-reload watcher for `mobile/app/lib/**/*.dart`, DevTools open action.
- Emulator ytm-test (x86_64 Android 15) started; scrcpy interactive window launched; debug Sonelix Dev (separate `.dev` package) installed and Flutter run attached. Auto-reload confirmed by dashboard status (change detected in `dev_design_overrides.dart`, hot reload timestamp recorded). Screenshot captured to local launch artifacts.
- Not fully proven: full DevTools/Widget Inspector interactive session capture, and automatic OpenCode-edit demo beyond watcher-triggered reload.

## Pending / blocked
- Physical Android device: full witnessed in-app updater flow (download, permission prompt, installer confirmation, install, restart, data retention) not executed; promote to stable only after this passes.
- iOS: no signed IPA/TestFlight/runtime verification on this Windows host; macOS CI/signing not executed.
- Emulator/Gradle concurrency avoided; Flutter tests were re-run locally (91 passed) but long-run device qualification still pending.

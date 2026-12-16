# Development status

Report updated: 2026-12-16 | Source (sonelix): `126c8e4` (main)

## Repositories (both public, by owner direction)
- Source: https://github.com/QubnexLab/sonelix
- APK distribution / reports: https://github.com/QubnexLab/sonelix-progress

## Releases
- Latest stable (published): v1.1.5+9 (`dev.ytmrs.ytm_mobile`, versionCode 9, arm64-v8a+x86_64). SHA-256: `73de62532adca0a380d2927e2c693c0e795493a15b5c21e969e7d389d0064fcc`. Signer SHA-256: `be1a65b50a4a092a1dab0954c32d43d338414d3da5db29b7d70d82cb84f25a57`.
- Pre-release (published): v1.1.6+10 (versionCode 10, same package/signer/ABIs). SHA-256: `8b8946986097995b02de41de31a904e1bac133e0e1089a80dea4acc193764fab`.
- Published pre-release: v1.1.7+11 (versionCode 11, same package/signer/ABIs). Universal APK SHA-256: `f7c199a11da8ab87484ecf1f2657debf557069a8e4b8574113cad0cef23be9d8`. Artifacts: universal + arm64-v8a + x86_64 APKs, AAB, SHA256SUMS.txt. Physical-device in-app update not verified. Default stable-channel installs will not select a pre-release; beta-channel installs can detect it.

## What changed in 1.1.7 source
- Updater is token-free and reads public GitHub Releases from `QubnexLab/sonelix-progress` (no manual token, no stored token). Stable/beta channel selection, startup/manual checks, SHA-256 verification, signer/package/versionCode checks, downgrade prevention.
- Release/CI docs and workflows prepared for public releases; Android/iOS workflows remain manual-dispatch only.
- Public README/docs/branding/screenshots/license/attribution/security policy added in source repo.

## Verification (evidence)
- `flutter analyze --no-pub`: clean.
- `flutter test --no-pub`: 88 passed.
- APK verification (local): package/version/signer/ABIs confirmed via aapt/apksigner; SHA-256 recorded.
- Emulator smoke (previous, 1.1.6 over 1.1.4): install upgrade preserved app data; 30m46s playback, no app ANR/fatal; not an in-app updater flow.

## Pending / blocked
- Physical Android device: in-app updater discover/download/install/cancel/retry/bad-checksum/wrong-signer/Wi-Fi gate/data-retention not executed.
- iOS: no signed IPA/TestFlight/runtime verification on this Windows host; macOS CI/signing not executed.
- Release not marked stable until physical-device qualification passes.


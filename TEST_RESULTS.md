# Verification

## 2026-12-16 (local, source 126c8e4 / release v1.1.7)
- `flutter analyze --no-pub`: PASS (clean).
- `flutter test --no-pub`: PASS (88 tests).
- Release package (1.1.7+11): PASS. aapt/apksigner verified `dev.ytmrs.ytm_mobile`, versionCode 11, versionName 1.1.7, signer SHA-256 `be1a65b50a4a092a1dab0954c32d43d338414d3da5db29b7d70d82cb84f25a57`, ABIs `arm64-v8a`+`x86_64`.
- Universal APK SHA-256: `f7c199a11da8ab87484ecf1f2657debf557069a8e4b8574113cad0cef23be9d8`.
- Secret/PII scan (source tree): PASS (no tracked secrets/PII/internal reports/sonelix-progress token refs; keystore/local properties ignored).

## 2026-12-15 (emulator, 1.1.6+10 over 1.1.4+8)
- Upgrade install preserved app data (firstInstallTime/queue/Recently played). PASS.
- 30m46s playback (PID stable), no app ANR/fatal; media keys toggled state. PASS (smoke, emulator).
- Not an in-app updater flow. Physical-device updater qualification: BLOCKED (no device).

## Not run / not claimed
- Physical-device in-app update flow (discover/download/install/cancel/retry/bad checksum/wrong signer/Wi-Fi-only/data retention): NOT RUN.
- iOS build/signing/TestFlight/runtime: NOT RUN.
- 30-minute real-device stability and audio-quality qualification: NOT RUN.

## 2026-12-16 (release publication)
- GitHub pre-release 1.1.7 published in QubnexLab/sonelix-progress with universal/arm64/x86_64 APK, AAB, SHA256SUMS.txt. PASS (published).
- Anonymous releases API access: PASS (curl).
- Anonymous asset download redirect: PASS.
- Stable-channel auto-detection of this pre-release: NO (by design; default channel is stable). Beta-channel detection: expected YES (code path). Real-device confirmation: NOT RUN.


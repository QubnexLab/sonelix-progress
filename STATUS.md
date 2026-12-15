# Development status

Report updated: 2026-12-15T07:09:36+00:00 | Source commit: `95c253bef440e3a27d861c31c7e42617eeef60da`

Modified tracked files (reviewed names): `locales/en-US/settings.ftl`, `mobile/app/lib/src/update/update_constants.dart`, `mobile/app/lib/src/update/update_controller.dart`, `mobile/app/lib/src/update/update_settings_section.dart`, `mobile/app/pubspec.yaml`, `mobile/app/test/update_controller_test.dart`, `mobile/tool/device-update-test.ps1`, `src/main.rs`, `src/ui/mod.rs`, `src/ui/pages.rs`

Other modified tracked paths (names withheld): 0

Active: Sonelix 1.1.5+9 signed release is built, tested and uploaded to the private progress repository. Updater implementation is complete in source; end-to-end in-place device update is still unverified.

Latest signed release: Sonelix 1.1.5+9 (SHA-256 73de62532adca0a380d2927e2c693c0e795493a15b5c21e969e7d389d0064fcc, code 9, package dev.ytmrs.ytm_mobile, arm64-v8a + x86_64) uploaded to private release v1.1.5 with SHA256SUMS.txt. Remote download re-verified at the same hash. Signer SHA-256 be1a65b50a4a092a1dab0954c32d43d338414d3da5db29b7d70d82cb84f25a57 matches the installed 1.1.4+8 identity. GitHub reports v1.1.5 as latest non-prerelease.

Installed baseline: Sonelix 1.1.4+8 (SHA-256 525544d..., code 8, same signer, package dev.ytmrs.ytm_mobile) remains installed on emulator-5554; the emulator is stopped to conserve host RAM. No USB device is connected, so the 1.1.5 to 1.1.6 in-place updater test has not run.

Source milestones: `531030d` updater (startup check at most once/24h, manual check, stable/pre-release channels, Wi-Fi-only gate, streamed download with cancel/retry, mandatory SHA-256 + package ID + newer version code + signer verification, FileProvider installer hand-off, secure optional token). `da6f118` private CI hardening: all inherited workflows manual-only, debug-signed APKs never published, signer guard, separate iOS checksum manifest. Flutter 80 / Python 10 passed and analyze is clean on `da6f118`.

Pending: 1.1.6+10 test release, physical-device in-place update (required before claiming updater verification), 30-minute interactive stability test, playlist persistence/replay deep test, Insights charts, full settings backup/restore UI, drag reorder playlists, DSP qualification, iOS macOS/signing/TestFlight handoff. No public publish.

Pending verified completion: Guest local library without provider availability, Uninterrupted 30-minute local playback with host output, Studio Artwork 30-minute PCM qualification, Anonymous Home, Anonymous Search, Album, artist, playlist navigation, Background audio and media notification, Queue play-next, append, move, remove, clear, jump, Now Playing and mini player, Plain and synchronized lyrics, Local file playback, Explore, charts, related songs and comments, Android release, Built-in updater (Android), Built-in updater (iOS), iOS, Original theme layout parity.

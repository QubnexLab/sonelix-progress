# Development status

Report updated: 2026-12-15T08:09:32+00:00 | Source commit: `6aaf0dfff09db79189009d4bf67a28ddba7bb5ae`

Modified tracked files (reviewed names): `locales/en-US/settings.ftl`, `mobile/docs/feature-parity.md`, `src/main.rs`, `src/ui/mod.rs`, `src/ui/pages.rs`

Other modified tracked paths (names withheld): 0

Active: Sonelix 1.1.6+10 signed test build is published as a private pre-release; 1.1.5+9 remains the latest stable release. The 30-minute playback stability run passed on the x86_64 emulator with no app ANR or fatal exception; the in-app updater flow remains unexecuted because no USB Android device is connected and no read-only private-release token has been entered on a device.

Stable release v1.1.5: Sonelix 1.1.5+9 (SHA-256 73de62532adca0a380d2927e2c693c0e795493a15b5c21e969e7d389d0064fcc, versionCode 9, package dev.ytmrs.ytm_mobile, arm64-v8a + x86_64, source 531030d30972158ef0f6925e0f7d5fe35c7c95ca). Published to private release v1.1.5 with SHA256SUMS.txt; remote download re-verified at the same hash; GitHub reports it as latest non-prerelease.

Test pre-release v1.1.6: Sonelix 1.1.6+10 (SHA-256 8b8946986097995b02de41de31a904e1bac133e0e1089a80dea4acc193764fab, versionCode 10, package dev.ytmrs.ytm_mobile, arm64-v8a + x86_64, source 741fab4cab735d75e34236763a33dfbea1d59168) published as pre-release v1.1.6 with SHA256SUMS.txt; remote download re-verified at the same hash. Both APKs are signed by certificate SHA-256 be1a65b50a4a092a1dab0954c32d43d338414d3da5db29b7d70d82cb84f25a57, matching the installed app. Build-time checks confirmed package ID, version code, ABI inventory, REQUEST_INSTALL_PACKAGES and the updater FileProvider.

Emulator evidence: 1.1.6+10 was installed over 1.1.4+8 with adb (versionCode 10, firstInstallTime 2026-12-13 11:43:48 preserved, queue and Recently played restored). Playback ran 30m46s from 13:06:38 to 13:37:24 +05:30 under PID 1979 with no dev.ytmrs ANR or fatal exception; media-key toggles changed state. One System UI ANR appeared at boot under host memory pressure. This is not an in-app updater run, and no physical device is attached.

Source milestones: 531030d updater (startup check at most once per 24 hours, manual check, stable/pre-release channels, Wi-Fi-only gate, streamed download with cancel/retry, mandatory SHA-256 + package ID + newer version code + signer verification, FileProvider installer hand-off, secure optional token). da6f118 manual-only CI with signer guards and separate iOS checksum manifest. 741fab4 1.1.6 test build (iOS startup-check guard, sanitized release-tag filename, non-blocking device-test serial). 7d05c65 device qualification checklist. Flutter 81 / Python 10 passed and analyze is clean at 741fab4.

Pending: physical-device 1.1.5 to 1.1.6 update through the in-app updater, including cancel, retry, invalid checksum, incorrect signer, Wi-Fi-only enforcement and data-retention checks; playlist persistence/replay deep test; Insights charts; full settings backup/restore UI; drag reorder playlists; DSP qualification; iOS macOS/signing/TestFlight handoff. Updater is not claimed fully verified. No public publish.

Pending verified completion: Guest local library without provider availability, Uninterrupted 30-minute local playback with host output, Studio Artwork 30-minute PCM qualification, Anonymous Home, Anonymous Search, Album, artist, playlist navigation, Background audio and media notification, Queue play-next, append, move, remove, clear, jump, Now Playing and mini player, Plain and synchronized lyrics, Local file playback, Explore, charts, related songs and comments, Android release, Built-in updater (Android), Built-in updater (iOS), iOS, Original theme layout parity.

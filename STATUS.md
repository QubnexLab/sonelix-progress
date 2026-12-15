# Development status

Report updated: 2026-12-15T07:32:02+00:00 | Source commit: `edbc97de6c69ff09dcc86d3c706748706d124c88`

Modified tracked files (reviewed names): `locales/en-US/settings.ftl`, `src/main.rs`, `src/ui/mod.rs`, `src/ui/pages.rs`

Other modified tracked paths (names withheld): 0

Active: Sonelix 1.1.6+10 signed test build is published as a private pre-release; 1.1.5+9 remains the latest stable release. Updater device qualification and the 30-minute stability test are still unexecuted because no USB Android device is connected and no read-only private-release token has been entered on a device.

Stable release v1.1.5: Sonelix 1.1.5+9 (SHA-256 73de62532adca0a380d2927e2c693c0e795493a15b5c21e969e7d389d0064fcc, versionCode 9, package dev.ytmrs.ytm_mobile, arm64-v8a + x86_64, source 531030d30972158ef0f6925e0f7d5fe35c7c95ca). Published to private release v1.1.5 with SHA256SUMS.txt; remote download re-verified at the same hash; GitHub reports it as latest non-prerelease.

Test pre-release v1.1.6: Sonelix 1.1.6+10 (SHA-256 8b8946986097995b02de41de31a904e1bac133e0e1089a80dea4acc193764fab, versionCode 10, package dev.ytmrs.ytm_mobile, arm64-v8a + x86_64, source 741fab4cab735d75e34236763a33dfbea1d59168) published as pre-release v1.1.6 with SHA256SUMS.txt; remote download re-verified at the same hash. Both APKs are signed by certificate SHA-256 be1a65b50a4a092a1dab0954c32d43d338414d3da5db29b7d70d82cb84f25a57, matching the installed app. Build-time checks confirmed package ID, version code, ABI inventory, REQUEST_INSTALL_PACKAGES and the updater FileProvider.

Installed baseline: Sonelix 1.1.4+8 (SHA-256 525544d..., versionCode 8, same signer, package dev.ytmrs.ytm_mobile) remains installed on emulator-5554; the emulator is stopped and no physical device is attached, so no in-place updater run has occurred.

Source milestones: 531030d updater (startup check at most once per 24 hours, manual check, stable/pre-release channels, Wi-Fi-only gate, streamed download with cancel/retry, mandatory SHA-256 + package ID + newer version code + signer verification, FileProvider installer hand-off, secure optional token). da6f118 manual-only CI with signer guards and separate iOS checksum manifest. 741fab4 1.1.6 test build (iOS startup-check guard, sanitized release-tag filename, non-blocking device-test serial). 7d05c65 device qualification checklist. Flutter 81 / Python 10 passed and analyze is clean at 741fab4.

Pending: physical-device 1.1.5 to 1.1.6 update through the in-app updater, including cancel, retry, invalid checksum, incorrect signer, Wi-Fi-only enforcement and data-retention checks; 30-minute playback stability test; playlist persistence/replay deep test; Insights charts; full settings backup/restore UI; drag reorder playlists; DSP qualification; iOS macOS/signing/TestFlight handoff. Updater is not claimed fully verified. No public publish.

Pending verified completion: Guest local library without provider availability, Uninterrupted 30-minute local playback with host output, Studio Artwork 30-minute PCM qualification, Anonymous Home, Anonymous Search, Album, artist, playlist navigation, Background audio and media notification, Queue play-next, append, move, remove, clear, jump, Now Playing and mini player, Plain and synchronized lyrics, Local file playback, Explore, charts, related songs and comments, Android release, Built-in updater (Android), Built-in updater (iOS), iOS, Original theme layout parity.

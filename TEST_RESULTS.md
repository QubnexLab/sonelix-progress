# Verification

Sonelix source milestone: `3ed2f75`. See revision-specific checks below.

Verified baseline: 53 Flutter tests and clean analysis at `554e9b2`; 3 Python audio diagnostics tests. Earlier desktop regression: 1,001 passed, 45 ignored.

APK and bundle signers matched Studio Artwork. Prior engine-only ABI check missed unsupported ARMv7 plugin directories. At `5e677f1`, all three ABI guard tests and three audio diagnostic tests passed. Both emulator integration tests passed before cleaning and compiling the release. Subsequent local FLAC import reached PLAYING, but background verification found a release-only missing notification icon crash; this is not a media-controls pass. Seven Python tests cover ABI inventories, compiled notification-resource identity and audio diagnostics. In-place update retained UID, first-install timestamp and byte-identical preferences and engine data file. Android app info and Home showed Sonelix; Home captured in light and dark system modes.

Emulator stability and upgrade smoke (2026-12-15): 1.1.6+10 installed over 1.1.4+8 with adb kept firstInstallTime, queue and Recently played data; playback ran 30m46s (13:06:38-13:37:24 +05:30) under a stable PID with no dev.ytmrs ANR or fatal exception. Media-key events changed playback state. This is not the in-app updater flow; physical-device qualification remains blocked.

Latest observed build-directory outputs (file time UTC; source commit not inferred):
- analyze.txt: clean at 2026-12-13T06:22:02+00:00
- app-release.aab: present (45775908 bytes); presence alone does not verify signing at 2026-12-13T06:48:48+00:00
- app-release.apk: present (48575224 bytes); presence alone does not verify signing at 2026-12-13T06:37:08+00:00
- tests.txt: 52 passed at 2026-12-12T20:23:28+00:00
- analyze: exit 0 at `741fab4` (2026-12-15T07:14:40+00:00; local worktree)
- audio-tests: exit 0; 6 passed at `3716dba` (2026-12-14T08:22:50+00:00; local worktree)
- flutter-test: exit 0; 81 passed at `741fab4` (2026-12-15T07:14:40+00:00; local worktree)
- python-audio-tests: exit 0; 10 passed at `741fab4` (2026-12-15T07:14:40+00:00; local worktree)

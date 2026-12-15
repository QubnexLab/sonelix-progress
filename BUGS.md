# Known issues

- OPEN: intermittent host output loss while Android reports playback. Cause unresolved.
- BLOCKED: Android updater device qualification (in-app discover/download/verify/install, cancel, retry, bad checksum, wrong signer, Wi-Fi-only gate, data retention) awaits a USB device and a read-only private-release token. 1.1.5 stable and 1.1.6 pre-release are published and remote hash-verified; no in-place update has run.
- PASSED on emulator (not physical): 30m46s playback on 1.1.6+10, 13:06:38-13:37:24 +05:30, PID 1979 stable, media keys toggled state, no dev.ytmrs ANR or fatal exception. One System UI ANR at boot under host memory pressure.
- PARTIALLY VERIFIED on replacement install (`22fed00`/`c293fd8`, 1.1.0+3 a0bfe97c...): local fixture played; no `Invalid notification` crash and no app fatal exception in logcat; background/foreground restore, notification screenshot, pause/play/next/previous dispatch, single session/service confirmed. Prior run verified in-app seek to 960000ms. Lock-screen controls unverified (keyguard disabled); this run's UI seek tap inconclusive due emulator UI instability.
- FIXED IN SOURCE at `dc2f233`: Explore previously tried to cast the engine response envelope itself to a list.
- FIXED: release packaging now excludes unsupported ABIs and verifies native inventories/resources before acceptance.
- Sonelix: iOS launch and upgrade remain unverified on macOS; public name clearance incomplete.
- OPEN: historical queue recovery awaiting confirmation. Sonelix upgraded in place; this did not recover the prior queue.
- FIXED IN SOURCE at `6614938`: after long seeks, the active lyric row could be unmounted; scrolling by its widget context did nothing. Now scrolls by line index.
- OPEN: premature completion at 17:26; source file decodes for 32 minutes. Expanded event-position telemetry at `a0ecc0e` awaits a reproduction.
- BLOCKED at last preflight: required Realtek route unavailable; queue preserved.
- FIXED IN SOURCE at `554e9b2`: guest catalog waited for account data.

Current matrix exceptions:
- FAILED: Uninterrupted 30-minute local playback with host output
- BLOCKED: Built-in updater (iOS)
- BLOCKED: iOS

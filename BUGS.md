# Known issues

- BLOCKED: Physical-device in-app updater qualification (discover/download/verify/install, cancel, retry, bad checksum, wrong signer, Wi-Fi-only gate, data retention). No USB Android device connected.
- BLOCKED: iOS signed build/TestFlight/runtime verification (no macOS signing/runtime evidence).
- OPEN: Flutter-built `libapp.so` can embed local build source paths; publish CI-built or neutral-path artifacts for public distribution.
- OPEN: Intermittent host output loss while Android reports playback (historical, cause unresolved).
- OPEN: Historical queue recovery after old upgrades (needs confirmation).
- OPEN: Premature playback completion reported previously; needs reproduction with current build.
- FIXED IN SOURCE: release ABI/resource checks accept AAB layout (`mobile/tool/check_release_abis.py`).
- FIXED IN SOURCE: updater build-only version comparison uses version+build number.

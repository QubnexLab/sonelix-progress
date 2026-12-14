# Verification

Sonelix source milestone: `3ed2f75`. See revision-specific checks below.

Verified baseline: 53 Flutter tests and clean analysis at `554e9b2`; 3 Python audio diagnostics tests. Earlier desktop regression: 1,001 passed, 45 ignored.

Previous installed universal APK: Sonelix (`b6ef558`), SHA-256 `987ffb7ff63eb11c139c56e130b0ecbd1e3ed17a0082afbc8f34126150095f9f`. APK and bundle signers matched Studio Artwork. Prior engine-only ABI check missed unsupported ARMv7 plugin directories. At `5e677f1`, all three ABI guard tests and three audio diagnostic tests passed. Both emulator integration tests passed before cleaning and compiling the release. Subsequent local FLAC import reached PLAYING, but background verification found a release-only missing notification icon crash; this is not a media-controls pass. Seven Python tests cover ABI inventories, compiled notification-resource identity and audio diagnostics. Replacement 1.1.0+3 universal SHA-256: `a0bfe97c7a08fe8215e15641958e78c3bd44c6a672aaa2391428290ab0d08568`; installed in place with preserved data, runtime controls pending. All four P0 artifacts matched the 1.0.1 signer; installed P0 universal SHA-256: `12f906798d9cf67148ce52a5e2974300f4355b24035599fe616f9c7972f96300`. Cold launch: 10779 ms on this run. In-place update retained UID, first-install timestamp and byte-identical preferences and engine data file. Android app info and Home showed Sonelix; Home captured in light and dark system modes.

Latest observed build-directory outputs (file time UTC; source commit not inferred):
- analyze.txt: clean at 2026-12-13T06:22:02+00:00
- app-release.aab: present (45775908 bytes); presence alone does not verify signing at 2026-12-13T06:48:48+00:00
- app-release.apk: present (48575224 bytes); presence alone does not verify signing at 2026-12-13T06:37:08+00:00
- tests.txt: 52 passed at 2026-12-12T20:23:28+00:00
- analyze: exit 0 at `598884b` (2026-12-14T17:26:02.201436+00:00; local worktree)
- audio-tests: exit 0; 6 passed at `3716dba` (2026-12-14T08:22:50+00:00; local worktree)
- flutter-test: exit 0; 62 passed at `598884b` (2026-12-14T17:26:02.201436+00:00; local worktree)
- python-audio-tests: exit 0; 10 passed at `598884b` (2026-12-14T17:26:02.201436+00:00; local worktree)

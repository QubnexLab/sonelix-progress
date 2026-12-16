# Feature parity / status

| Scope | Status | Notes |
|---|---|---|
| Android release packaging (APK/AAB/splits/checksums/signer) | PASS (local build) | 1.1.7+11 verified locally; publish pending. |
| Built-in updater (Android) | PARTIAL | Token-free public-release updater implemented and unit-tested; physical-device in-app install flow not verified. |
| Stable/beta update channels | PARTIAL | Implemented/tested in code; real release-channel behavior pending published releases. |
| SHA-256/signer/package/version verification | PASS (code/tests) | Enforced in updater and build checks. |
| Android install/upgrade data preservation | PARTIAL | Emulator upgrade smoke passed; in-app updater path not verified. |
| Anonymous Home/Search/Library navigation | PARTIAL | Existing functionality; needs full runtime regression. |
| Playback/queue/lyrics controls | PARTIAL | Core features exist; full device qualification pending. |
| Background audio / media notification | PARTIAL | Emulator smoke showed playback/controls; device qualification pending. |
| Explore/charts/related/comments | PARTIAL | Implemented in source historically; not fully re-qualified in this run. |
| Smart Library / Listening Insights | PARTIAL | Basic history/favorites exist; full insights/backup UI not completed. |
| DSP/EQ/Reverb/ReplayGain | MISSING/UNVERIFIED | No genuine DSP qualification in this run. |
| iOS app/runtime/TestFlight | BLOCKED | No signed iOS build/runtime evidence. |
| Built-in updater (iOS) | BLOCKED | Depends on Apple distribution path. |

Timed-line long seeks and taps: two original-fixture cases passed on the Android emulator in motion and reduced-motion modes. Live provider delivery unqualified.

Sonelix: Android display name and Home checked on-device; signed upgrade passed. iOS device appearance unverified.

1.1 release packaging: verified ARM64 and x86_64 inventories, split/universal APK signatures and signed AAB. Runtime qualification remains separate.

Explore moods/genres: implemented in source using provider groups and existing detail routes; not in the installed P0 APK. No DSP or audible-playback qualification inferred.

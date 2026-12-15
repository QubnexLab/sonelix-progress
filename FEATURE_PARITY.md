# Feature parity

| Scope | Status |
|---|---|
| Guest local library without provider availability | PARTIAL |
| Uninterrupted 30-minute local playback with host output | FAILED |
| Studio Artwork 30-minute PCM qualification | NOT TESTED |
| Anonymous Home | PARTIAL |
| Anonymous Search | PARTIAL |
| Album, artist, playlist navigation | PARTIAL |
| Background audio and media notification | PARTIAL |
| Queue play-next, append, move, remove, clear, jump | PARTIAL |
| Now Playing and mini player | PARTIAL |
| Plain and synchronized lyrics | PARTIAL |
| Local file playback | PARTIAL |
| Explore, charts, related songs and comments | MISSING |
| Android release | PARTIAL |
| Built-in updater (Android) | PARTIAL |
| Built-in updater (iOS) | BLOCKED |
| iOS | BLOCKED |
| Original theme layout parity | PARTIAL |

Timed-line long seeks and taps: two original-fixture cases passed on the Android emulator in motion and reduced-motion modes. Live provider delivery unqualified.

Sonelix: Android display name and Home checked on-device; signed upgrade passed. iOS device appearance unverified.

1.1 release packaging: verified ARM64 and x86_64 inventories, split/universal APK signatures and signed AAB. Runtime qualification remains separate.

Explore moods/genres: implemented in source using provider groups and existing detail routes; not in the installed P0 APK. No DSP or audible-playback qualification inferred.

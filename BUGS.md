# Known issues

- OPEN: intermittent host output loss while Android reports playback. Cause unresolved.
- 1.0.1 universal APK and AAB: ARMv7 contained two plugin libraries without Flutter or Rust. New ABI guard in source; qualification pending.
- Sonelix: iOS launch and upgrade remain unverified on macOS; public name clearance incomplete.
- OPEN: historical queue recovery awaiting confirmation. Sonelix upgraded in place; this did not recover the prior queue.
- FIXED IN SOURCE at `6614938`: after long seeks, the active lyric row could be unmounted; scrolling by its widget context did nothing. Now scrolls by line index.
- OPEN: premature completion at 17:26; source file decodes for 32 minutes.
- BLOCKED at last preflight: required Realtek route unavailable; queue preserved.
- FIXED IN SOURCE at `554e9b2`: guest catalog waited for account data.

Current matrix exceptions:
- FAILED: Uninterrupted 30-minute local playback with host output
- BLOCKED: iOS

# Known issues

- OPEN: intermittent host output loss while Android reports playback. Cause unresolved.
- OPEN at installed `5e677f1`: playback crashes when posting media notification; release shrinker removed ic_notification. Keep rule and artifact regression guard at `22fed00`; runtime repair unverified.
- FIXED IN SOURCE at `dc2f233`: Explore previously tried to cast the engine response envelope itself to a list.
- FIXED at `5e677f1`: 1.0.1 advertised incomplete ARMv7 support. All four replacement artifacts passed full native-inventory checks.
- Sonelix: iOS launch and upgrade remain unverified on macOS; public name clearance incomplete.
- OPEN: historical queue recovery awaiting confirmation. Sonelix upgraded in place; this did not recover the prior queue.
- FIXED IN SOURCE at `6614938`: after long seeks, the active lyric row could be unmounted; scrolling by its widget context did nothing. Now scrolls by line index.
- OPEN: premature completion at 17:26; source file decodes for 32 minutes. Expanded event-position telemetry at `a0ecc0e` awaits a reproduction.
- BLOCKED at last preflight: required Realtek route unavailable; queue preserved.
- FIXED IN SOURCE at `554e9b2`: guest catalog waited for account data.

Current matrix exceptions:
- FAILED: Uninterrupted 30-minute local playback with host output
- BLOCKED: iOS

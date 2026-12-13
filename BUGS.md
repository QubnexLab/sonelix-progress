# Known issues

- OPEN: intermittent host output loss while Android reports playback. Cause unresolved.
- Sonelix: iOS launch and upgrade remain unverified on macOS; public name clearance incomplete.
- OPEN: release package absent after device test; reinstall verified, queue empty. Snapshot recovery awaiting confirmation.
- FIXED IN SOURCE at `6614938`: after long seeks, the active lyric row could be unmounted; scrolling by its widget context did nothing. Now scrolls by line index.
- OPEN: premature completion at 17:26; source file decodes for 32 minutes.
- BLOCKED at last preflight: required Realtek route unavailable; queue preserved.
- FIXED IN SOURCE at `554e9b2`: guest catalog waited for account data.

Current matrix exceptions:
- FAILED: Uninterrupted 30-minute local playback with host output
- BLOCKED: iOS

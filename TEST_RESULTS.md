# Verification

Verified baseline: 53 Flutter tests and clean analysis at `554e9b2`; 3 Python audio diagnostics tests. Earlier desktop regression: 1,001 passed, 45 ignored.

Last verified universal APK: Studio Artwork (`30ad20e`), SHA-256 `7e3b4eb83a5bbf88bf7043aee16f148eddf1ae97a588891581e281a5ded7cd2c`. ARM64, x86_64, universal APK and AAB verified for that release.

Latest observed build-directory outputs (file time UTC; source commit not inferred):
- analyze.txt: clean at 2026-12-12T20:22:59+00:00
- app-release.aab: present (45611909 bytes); presence alone does not verify signing at 2026-12-12T20:35:53+00:00
- app-release.apk: present (48429757 bytes); presence alone does not verify signing at 2026-12-12T20:26:45+00:00
- tests.txt: 52 passed at 2026-12-12T20:23:28+00:00
- analyze: exit 0 at `6614938` (2026-12-13T05:44:44+00:00; local worktree)
- audio-tests: exit 0; 3 passed at `24dbf6e` (2026-12-13T05:14:13+00:00; local worktree)
- flutter-test: exit 0; 54 passed at `24dbf6e` (2026-12-13T05:14:12+00:00; local worktree)

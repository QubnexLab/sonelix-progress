# Verification

Sonelix source milestone: `3ed2f75`. See revision-specific checks below.

Verified baseline: 53 Flutter tests and clean analysis at `554e9b2`; 3 Python audio diagnostics tests. Earlier desktop regression: 1,001 passed, 45 ignored.

Last verified universal APK: Studio Artwork (`30ad20e`), SHA-256 `7e3b4eb83a5bbf88bf7043aee16f148eddf1ae97a588891581e281a5ded7cd2c`. ARM64, x86_64, universal APK and AAB verified for that release.

Latest observed build-directory outputs (file time UTC; source commit not inferred):
- analyze.txt: clean at 2026-12-13T06:22:02+00:00
- app-release.aab: present (45775908 bytes); presence alone does not verify signing at 2026-12-13T06:48:48+00:00
- app-release.apk: present (48575224 bytes); presence alone does not verify signing at 2026-12-13T06:37:08+00:00
- tests.txt: 52 passed at 2026-12-12T20:23:28+00:00
- analyze: exit 0 at `3ed2f75` (2026-12-13T06:22:02+00:00; local worktree)
- audio-tests: exit 0; 3 passed at `3ed2f75` (2026-12-13T06:21:48+00:00; local worktree)
- flutter-test: exit 0; 56 passed at `3ed2f75` (2026-12-13T06:23:07+00:00; local worktree)

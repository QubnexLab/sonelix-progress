# Feature parity (high level)

## Android
- Public token-free updater: implemented (stable/beta channels, GitHub Releases, SHA-256/signer/package/version checks). In-place update observed on emulator 1.1.7->1.1.8; physical-device witnessed flow pending.
- Release artifacts: v1.1.8+12 pre-release published (universal/arm64/x86_64/AAB/SHA256SUMS).

## iOS
- Update UI guarded as unsupported on iOS. No signed IPA/TestFlight/runtime verification on this host.

## Live Studio (dev)
- Emulator + scrcpy + dashboard + Flutter debug hot reload: functional locally (Windows 8GB, x86_64 emulator). Auto-reload watcher works. DevTools integration partially verified.

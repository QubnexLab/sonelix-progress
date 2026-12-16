# Known bugs / risks

## Open
- P0 updater qualification incomplete on physical device: in-place 1.1.7->1.1.8 update observed on emulator, but permission prompt/installer confirmation UI was not visually captured; physical-device witnessed flow still required before stable promotion.
- Live Studio: DevTools/Widget Inspector URL auto-capture not confirmed; DevTools can be opened manually via Flutter tooling.
- Dashboard HTML buttons for DevTools/auto-reload toggle may not be visible depending on patch state; backend endpoints exist (`/api/open-devtools`, `/api/auto-reload`).
- No iOS runtime/TestFlight verification (Windows host).

## Fixed (source)
- Updater install-resume false-success path (1.1.8): verified download persisted, permission resume, success only after installed versionCode increases.

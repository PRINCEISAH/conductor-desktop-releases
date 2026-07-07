# Conductor Desktop — Releases

Public host for built **Conductor** macOS/Windows release artifacts and the
Sparkle/WinSparkle auto-update appcast feed.

- Source code lives in the private `conductor-desktop` repo.
- This repo only exists because Sparkle/WinSparkle fetch updates
  unauthenticated, which a private repo can't serve.
- The `appcast` release hosts the permanent feed URL (`appcast.xml` /
  `appcast-windows.xml`) — do not delete it.
- Each version release (`vX.Y.Z`) hosts that version's signed, notarized
  installer.

# Tricyclette Racing Manager — V6.5 RC2 Integrated Session Preview

- **Preview URL:** https://raceverse-api.github.io/tricyclette-v6-preview/
- **Authoritative Source Commit:** `573859dc4b766ac4ba8d6f03133af9524be37b0d`
- **Source Branch:** `integration/v65-unified-visual-rc1`
- **Included Handover:** DEV Session Agent `2d06445f5c989f43a6fdd2aa610e9d122107e5d7` (`f9c877e`)
- **Previous Rollback Commit:** `86dfdd06c2f9c5c0f1e6f17bfb71da13c54cf38f`
- **Deployed (UTC):** 2026-12-15T21:28:30Z
- **Unity Version:** `6000.2.15f1` (WebGL, uncompressed, TricycletteResponsive template)
- **Automated Verification:** `build-check.sh` PASS · `986/986` Unit Tests PASS · `14/14` Unity Batchmode Parity PASS

## Artifact Provenance (SHA-256)

```
de454c3b162da52104693fa9df57d277d32d0a41397a63231ca0fb678c75856a  index.html
bc47fc236a60ff2ac52d615cda31d11839bc8113eecbbedb94e0a279e796716c  Build/WebGL.data
a6b77758dc9c99a7c8d84b2766f0eef977ff1029f132e105f6189206698874c5  Build/WebGL.wasm
fc908f11ab3348021071c1b6425f2dd168105519d67354e2c39ba576e230f1ea  Build/WebGL.framework.js
```

## Included in This Test Preview
- P0 WebGL Audio Silence fix (`preloadAudioData: 1`, explicit `LoadAudioData()`, Unity 6 `AudioContext` gesture unlock tracker, live `AudioListener.volume` sync)
- DEV Practice, DEV Qualifying, and DEV Test Race sandbox launcher
- Practice & Qualifying interactive tyre controls (`TYRES`) and `CALL TO PITS`
- `1x` default session start speed + centralized `SessionPauseController` (auto-pause for Setup, Feedback, Tyre Control, Session Menu; exact speed restoration on close)
- Top-right Session Hamburger Menu with `SESSION SETTINGS` (`DRIVER DOTS: ON/OFF`, `ALL / TOP 3 / MY TEAM / RIVALS`, Reduce Motion, Audio)
- Always-visible top-right `× CLOSE` on Full Live Timing HUD (Practice, Qualifying, Race)
- TRACK mode 1-finger/left-drag pan + pinch/wheel zoom; FOLLOW mode pinch/wheel zoom + controlled angle drag + terrain collision safety (redundant `+/-` buttons removed)
- Practice & Qualifying R7 Race-style left leaderboard parity
- CRE consecutive-GP `RECOMMENDATION APPLIED` state reset + duplicate-apply guard
- Restored Career Home hero (Vesio artwork + transparent upper-right Broadcast Classic map, zero dark box) + bright map-free WORLD > CALENDAR
- Principal `FIRST NAME` + `SURNAME` fields & Career Hub top-right `‹ HOME` navigation

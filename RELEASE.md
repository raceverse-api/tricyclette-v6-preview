# Tricyclette Racing Manager — V6.5 Unified RC2 Test Preview

- **Source Repository:** `TricycletteRacingManager` (`integration/v65-unified-visual-rc1`)
- **Final Integrated Source Commit:** `38979dc68f27cfb1e19c749ced2695ebb158f272`
- **Previous Deployed Preview (Rollback Reference):** `2e3253dbc64d9a3df070104e9cb21817f5dfccb4`
- **Unity Version:** `6000.2.15f1` (`m_ShowUnitySplashScreen: 0`, `m_ShowUnitySplashLogo: 0`)
- **Build Date:** 2026-12-17

## Included Scope
- Complete V6.5 functional baseline (`A+B+C+D+E`), Visual Parity V1–V3, New Career B2, Preferences Alternative A, Grand Prix Cinematic Key Art & Transparent Broadcast Classic Circuit Maps, branded MP4 loading & zero Unity splash.
- Parity-22 (`abc020c9`): Hamburger visual height parity, canonical 3px leaderboard constructor colours, B2 two-column `SESSION SETTINGS`.
- P0-23 (`3b16b167`): Strict modal input isolation (`TrmModalInputGuard`) & domain-level CRE recommendation idempotency.
- UX-40 (`68856e86`): Unified B2 Session Workspace (Timing, continuous GL Weather envelope, Setup with CRE/RE evidence & confidence badges, Tyres).
- Wave 1 (`2bf6929b`): P1-A (`29c28d52`), P1-B (`9a5e0790`), P1-C (`c3a5bcc9`), Final-Lap DNF/DSQ propagation & persistence (`02fe9e73`).
- Wave 2 (`e26febf0`): PO-approved UX-38 Individual Physical Tyre Sets (`c16f4fc9`, 5 permanently expanded solid compound cards, 19 sets, wear persistence).
- Final Integration (`38979dc6`): Hotfix (`d3a5b20d` — Career Hub return routing & canonical `LIGHT RAIN` formatting) + QA-14-passed Race Pit Wall Physical Tyre Inventory & Pit-Control Corrections (`8eff3bc0`).
- **Excluded:** Uduntu Phase C (not merged or deployed).

## Automated Verification (`38979dc68f27cfb1e19c749ced2695ebb158f272`)
- `./scripts/build-check.sh`: **PASS** (`0` errors)
- `./scripts/run-tests.sh`: **1,011 / 1,011 PASS** (`0` failures)
- `./scripts/run-unity-parity-tests.sh`: **15 / 15 PASS** (`0` failures)

## Validated WebGL Artifact SHA-256 Hashes
| Artifact | SHA-256 |
|---|---|
| `Build/WebGL.data` | `1c9803642c31f245dcc3eb382f6635a165db980de2ee97b4fc78008d614ca13a` |
| `Build/WebGL.wasm` | `608f98714019472d6807bc8d6469b7b6e4accef7992117dac36040db04af953e` |
| `Build/WebGL.framework.js` | `534b7b0cdc8a511b03968f9bb13502292b42685f9305fb7d1334f1badd42a64c` |
| `Build/WebGL.loader.js` | `3361abae4e4dbd182998326301a67453fb87b8d7ae9815726051295fb5589e11` |
| `index.html` | `de454c3b162da52104693fa9df57d277d32d0a41397a63231ca0fb678c75856a` |
| `media/loading.mp4` | `93a1b18f2f2ae920904fc520b835f76454f8c997b5ca1e4c87664d9df5faee39` |
| `media/loading_poster.jpg` | `37ed0442ab07183993cbcfb8e2f66425e3841ba0d1a54561de0c3baa10c7b967` |

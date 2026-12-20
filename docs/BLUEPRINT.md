# Lounge blueprint (not built yet)

Status: B1 + B2 built as TV v16 (unverified on device). A, C, D, E still open.
Source: the grill-me session (2026-12-19) plus the Settings/volume request.

## Decisions (settled in grill-me)
- **Audience:** Eric's own box only. No onboarding, multi-TV-model support or accounts.
- **Remote security:** shared-key model is accepted (home Wi-Fi + regenerable key in Settings). No per-phone approval.
- **Updates:** audit the self-update path (signature-verified, bad release can't brick the box) and write a rollback runbook (sideload previous APK over ADB).
- **Scope:** nothing to remove. **Feature freeze** until the on-device verification pass is done (CLAUDE.md rule). Items B1/B2 below are Eric's explicit requests, so they are exceptions, but build them only when he says so.
- **Versioning:** phone remote keeps its own build number; TV only links to it.
- **Orion photo credit:** "NASA, STScI, Caltech/IPAC (Roman Space Telescope)" (STScI page; reuse = public domain with credit). Done in v15.
- **Ship order:** ship, then verify everything on the TV in one ADB pass, run only when Eric says he's home. I ask before touching anything on the TV.

## Work items

### A. On-device verification pass (ADB) — do first
Run only when Eric says he's home. Checklist, each with "working" = what Eric sees:
1. TV v7 Home button → HDMI input switch.
2. TV v9 volume (superseded if B2 is built).
3. TV v11 paused TTL on Now Playing.
4. TV v13 HDMI 2 card shows the white Chromecast-logo card.
5. TV v14/v15 Orion background on Home and screensaver; Settings → About credit.
6. Phone builds 21–26: favourites art, tap-to-open-app (build 25), portrait lock (26).
Read logs/state over ADB while Eric uses the box. Preconditions: same network, ADB enabled on the box.

### B1. Settings cleanup (TV v16)
- Every Settings section is a heading that folds open/closed; collapsed by default, **Updates starts open** (keeps first-focus on "Check for updates"). Heading shows ▸/▾, OK toggles, body not composed while closed.
- Includes Patch Notes (titled "Patch Notes").
- Text fields (Bravia IP, PSK) must not open the keyboard on focus. The field wrapper takes D-pad focus; OK/tap enters edit mode and focuses the real field; Done or focus loss leaves edit mode.
- Files: `ui/settings/SettingsScreen.kt` (`Section`, `SettingsTextField`).
- Verify: unit tests, Paparazzi shot of collapsed Settings, then on the TV: scroll past fields with D-pad, no keyboard; OK opens it.

### B2. Phone volume controls the box, not the TV (TV v16)
- Phone volume/mute adjusts the Chromecast box's own `STREAM_MUSIC`; the Bravia volume calls stay in `BraviaControl` but are unused. Eric sets the TV to a fixed high volume.
- Phone display should read the box volume (drop the Bravia read in `RemoteBridge.volumeJson`).
- Files: `remote/RemoteBridge.kt` (`adjustVolume`, `volumeJson`, remove `VOLUME_TV_STEP`).
- Risks to check on the real box: (a) if HDMI-CEC volume control is on, the box's volume keys may still reach the TV; (b) passthrough audio (Dolby) is not attenuated by the box stream; (c) the volume overlay shows on the TV (`FLAG_SHOW_UI`), acceptable.
- Open question for Eric: also keep a Settings switch "Volume: box / TV"? Default recommendation: no, box only.
- Bump `APP_VERSION` to 16 with a patch note; B1 and B2 can ship together.

### C. Update-path audit + rollback runbook
- Audit: APK signature check before install, behaviour on a corrupt/partial download, version-downgrade handling.
- Deliverable: `docs/ROLLBACK.md` with the ADB sideload steps for the previous APK.

### D. Credit follow-up (optional)
- Confirm the Settings → About line matches STScI wording once more if the page changes.

### E. Housekeeping
- Update memory notes after each shipped item.
- Stale `.git/index.lock` can appear; delete only if no git process runs.

## Open questions for Eric
1. Build B1 + B2 together as v16? (recommended)
2. Keep a box/TV volume switch, or box only? (recommended: box only)
3. When to run A (needs you at home).

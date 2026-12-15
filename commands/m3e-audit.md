---
description: "Audit Android Jetpack Compose or Web UIs against all Material 3 Expressive rules and 6 gotchas (zero Monospace/emojis/jargon, Light Mode contrast, opaque sheets, single hazeSource, 120fps/safe holds, audible SoundPool + sync profile preview). Trigger via /m3e-audit."
---

# /m3e-audit — Expressive Tactile UI & Audio Audit

Inspect target Android/Web files against [SKILL.md](skills/material-3-expressive-theme/SKILL.md) (report file/line issues and fix defects):

1. **Zero Restraint Violations:** `FontFamily.Monospace` (`monospace` in CSS) == `0` (verify `tnum` numerals); Unicode emojis == `0`; dev jargon (`Phase`, `Room`, `KSP`, `In-Memory`, `UsageStatsManager`, `Test Synth`, lorem ipsum) == `0`.
2. **Theme & Bento Parity:** Verify all 5 modes (especially `Light` cards, switches, wireframes, and modal fields) use dynamic tokens with zero hardcoded dark colors, zero `1.dp` grey card outlines, and no 2-line wrapped segmented pills inside narrow Bento cards.
3. **Glass & Sheet Bleed-Through:** Verify every `ModalBottomSheet`/`Dialog` is `1.0f` opaque with `62%` scrim + blurred root screen (`14.dp` on `S+`), and strictly ONE `hazeSource` per root scrollable tab powers `Solid`/`Frosted`/`Transparent` floating UI.
4. **Motion, Holds & UX:** Verify peak `preferredDisplayModeId`, `graphicsLayer` animations, list `key`/`contentType`/`animateItem`, `touchSlop`-cancelling `3s` hold gestures (with quick-tap micro-hint & `Undo`/hold guard), 3-col permission rows, auto-derived inputs, and `navigationBarsPadding()` onboarding with `Skip`.
5. **Audio & Haptics:** Verify `Dispatchers.IO` versioned WAV cache, `USAGE_MEDIA` `SoundPool`, `360–920 Hz` Butterworth LPF + `volume.pow(1.25f)`, 3 distinct WAV banks (`Droplet`/`Wood`/`Glass`), synchronous profile preview, and lockstep `VibrationEffect`.

## Target Scope

Apply to: $ARGUMENTS

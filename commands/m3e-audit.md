---
description: "Audit an Android Jetpack Compose or Web UI codebase against all Material 3 Expressive rules and common gotchas (zero FontFamily.Monospace, zero emojis/jargon, Light Mode parity, solid opaque modal sheets, single Haze source, 120fps graphicsLayer motion, scroll-safe holds, and audible SoundPool profiles). Trigger via /m3e-audit or when reviewing/polishing a UI build."
---

# /m3e-audit — Expressive Tactile UI & Audio Codebase Audit

Audit the target Android Jetpack Compose (or Web/HTML) codebase strictly against the Material 3 Expressive design and engineering checklist, reporting concrete file/line findings and patching every defect found. If `material-3-expressive-theme` is installed, cross-reference [SKILL.md](skills/material-3-expressive-theme/SKILL.md).

## Audit Checklist

1. **Typography, Emojis & Consumer Copy Restraint:**
   - Scan source files for `FontFamily.Monospace` (`monospace` in CSS) -> **must be 0**. Verify numeric metrics use active sans font (`Plus Jakarta Sans`, `Outfit`, `Space Grotesk`, or `System`) with `fontFeatureSettings = "tnum"` (`tabular-nums`).
   - Scan strings for Unicode emojis (`🎨`, `💧`, `✅`, etc.) and developer jargon (`Phase 1/2/3/4`, `Room`, `KSP`, `In-Memory`, `UsageStatsManager`, `Test Synth`, `Developer Tools`, `Lorem`) -> **must be 0**.

2. **5-Mode Theme Parity & Bento Surfaces:**
   - Inspect every screen, onboarding card, wireframe preview, switch, and modal field for hardcoded dark backgrounds or dark-on-dark inks that break `Light` mode.
   - Check that cards use borderless tonal surface stepping (`canvas` -> `card` -> `elevated`) or diagonal Bento gradients rather than stiff `1.dp` grey outlines, and that multi-option segmented pills never wrap onto 2 lines inside narrow 2-column Bento tiles.

3. **Modal Bleed-Through & Window-Aware Haze Glass:**
   - Confirm every `ModalBottomSheet` and `Dialog` has `alpha = 1.0f` opaque `sheetContainer` / `sheetField` colors, zero `hazeEffect`, `Black 62%` scrim, and an animated `Modifier.blur(14.dp)` on the root screen behind open sheets (API 31+, bypassed in `LITE`).
   - Confirm strictly **one** `Modifier.hazeSource` exists per root tab `LazyColumn` (no nested `hazeSource`s) and `hazeEffect` covers floating dock, FAB, snackbar, and header pills with specular vertical rim + `LITE`/pre-API-31 fallback.

4. **120fps Rendering & Interaction Hygiene:**
   - Verify `preferredDisplayModeId` selects the highest same-resolution refresh rate in `MainActivity` when `!= LITE`.
   - Check every `LazyColumn` / `LazyRow` for unique `key`, `contentType`, and `Modifier.animateItem`; check animations use `graphicsLayer` / `drawBehind` rather than recomposing layouts; confirm `WavyProgressIndicator` isolates wave frames inside its leaf `Canvas`.
   - Verify high-commitment checklist actions require scroll-safe `3s` press-and-hold (`touchSlop` scroll cancellation, no `LazyColumn` gesture hijacking, `Undo`/hold guard on completed items), permissions use crisp 3-column rows, and onboarding has a top-right `Skip` pill with `navigationBarsPadding()` separation.

5. **SoundPool Audio & Synced Haptics Audit:**
   - Confirm cached WAV generation runs off main thread (`Dispatchers.IO`) into a versioned cache dir (deleting old dirs), uses `AudioAttributes.USAGE_MEDIA`, keeps fundamentals in `360–920 Hz` with Butterworth low-pass + `volume.pow(1.25f)`, implements 3 distinct banks (`Droplet`, `Wood`, `Glass`), updates active profile **synchronously before** playing previews, and fires lockstep `VibrationEffect` haptics even when sound is muted.

6. **Deliverable:** List all issues discovered with exact file/line references, apply fixes (unless user asked for read-only audit), and verify build/tests exit cleanly (`0`).

## Target Scope

Apply to: $ARGUMENTS

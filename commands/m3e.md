---
description: "Universal shortcut to load and apply the FULL Material 3 Expressive Theme design system across Android Jetpack Compose or Web (5 animated themes, tonal Bento surfaces, Google Fonts tnum, live Haze glass + opaque sheets, 120fps motion, 3 procedural SoundPool WAV banks, UX rules, and gotchas). Trigger via /m3e whenever importing the entire system instead of single parts."
---

# /m3e — Full Material 3 Expressive System

Import and apply the **entire** Material 3 Expressive design system to the user's target app, screen, or project.

## Load Complete Specification First

If present in your installed skills directory, read the full master skill and references before writing code:
1. [SKILL.md](skills/material-3-expressive-theme/SKILL.md)
2. [tokens-and-typography.md](skills/material-3-expressive-theme/references/tokens-and-typography.md)
3. [glass-sheets-and-components.md](skills/material-3-expressive-theme/references/glass-sheets-and-components.md)
4. [motion-gestures-and-sound.md](skills/material-3-expressive-theme/references/motion-gestures-and-sound.md)

## Non-Negotiable Core Summary (Also Applies Standalone)

- **5 Animated Themes (`220ms FastOutSlowInEasing`):** `OLED` (`#000000` default), `DARK` (`#121216`), `DUSK` (`#191926`), `LIGHT` (`#F8F8FC`, `#141526` ink — full parity), `SYSTEM`, plus 5 Bento palettes (`ORION` `#B4B8FF`, `OCEAN`, `FOREST`, `SUNSET`, `ROSE`) + Material You surface override (`API 31+`) + Web CSS parity.
- **Tonal Bento & Restraint:** Borderless `24.dp–28.dp` diagonal gradient cards with `8%` organic corner watermarks (`ScallopedCookieShape` 8-lobe, `FourLeafCloverShape`, `RoundedPentagonShape`) and double translucent scalloped icon halos. Zero `1.dp` grey outlines, zero Unicode emojis, zero developer jargon.
- **Typography:** Switchable `Plus Jakarta Sans` (default), `Outfit`, `Space Grotesk`, `System` (`font_certs.xml` + TTF fallback, `0.85x–1.20x` scale). **Ban `FontFamily.Monospace`**; use `fontFeatureSettings = "tnum"` (`tabular-nums`) on numbers/timers.
- **Haze Glass vs. Opaque Sheets:** Single `Modifier.hazeSource` per root scrollable tab for `Solid`/`Frosted` (`22.dp`, `0.78f`)/`Transparent` (`14.dp`, `0.52f`) floating dock, FAB, snackbar, and header pills (`backdrop-filter` on Web) with specular top rim. Keep every `ModalBottomSheet` **100% opaque (`1.0f`)** and blur the root screen (`14.dp` + `62%` scrim) behind open sheets.
- **120fps, UX & Audio:** Peak `preferredDisplayModeId`, `graphicsLayer` animations, `key`/`contentType`/`animateItem` lists, scroll-safe `3s` hold gestures (`touchSlop` cancel), auto-derived groupings, 3-col permission rows, skippable `navigationBarsPadding()` onboarding, and `SoundPool` (`USAGE_MEDIA`, versioned WAV cache, `360–920 Hz`, `volume.pow(1.25f)`, 3 distinct WAV banks `Droplet` / `Wood` / `Glass`, synchronous profile preview) paired with `VibrationEffect` haptics.

## Target Scope

Apply to: $ARGUMENTS

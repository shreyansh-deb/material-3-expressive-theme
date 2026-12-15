---
description: "Build or overhaul Material 3 Expressive screens and components (borderless Bento cards, Haze/CSS glass dock, 100% solid opaque modal sheets with blurred root, scalloped halos, wavy progress, 3-col permissions, 120fps scroll-safe 3s holds). Trigger via /m3e-ui."
---

# /m3e-ui — Bento Layouts, Glass, Sheets & 120fps Components

Read [glass-sheets-and-components.md](skills/material-3-expressive-theme/references/glass-sheets-and-components.md) and [motion-gestures-and-sound.md](skills/material-3-expressive-theme/references/motion-gestures-and-sound.md) when available, then apply:

1. **Borderless Bento Craft:** Use `24.dp–28.dp` tonal gradient cards (`20.dp–24.dp` padding) with `8%` organic corner watermarks and double `ScallopedHaloBadge` halos (`10%`/`20%`). Zero `1.dp` grey borders, zero Unicode emojis (`Icons.Rounded` only), zero dev jargon or lorem ipsum.
2. **Haze Glass vs. 100% Opaque Sheets:** Put strictly ONE `Modifier.hazeSource` per scrollable tab (`Solid`, `Frosted` `22.dp`/`0.78f`, `Transparent` `14.dp`/`0.52f` + vertical specular rim; CSS `backdrop-filter` on Web) covering ONLY floating dock, FAB, snackbar, and header pills. Keep every `ModalBottomSheet` **100% opaque (`1.0f`)** and blur the root container (`Modifier.blur(14.dp)` + `62%` scrim on API 31+, bypassed in `LITE`).
3. **Signature Components & Restraint:** Build `FloatingAdaptiveDock` (`64.dp` `CircleShape`, full `CircleShape` active pill, `120.dp+` scroll clearance, single-row segmented controls), `WavyProgressIndicator` (leaf `Canvas` `Path` reuse), `ExpressiveSnackbar`, `ExpressiveSwitch`, and C1-continuous `ScallopedCookieShape`/`FourLeafCloverShape`.
4. **120fps & Low-Friction UX:** Target peak `preferredDisplayModeId`, keep scales/lifts in `graphicsLayer`, use `key`/`contentType`/`animateItem` on lists, protect commitment actions with scroll-safe `3s` holds (`touchSlop` cancel + `500ms` ticks), auto-derive context (e.g., time-of-day buckets), render 3-column permission rows, and separate scrollable onboarding (`weight(1f)`) from `navigationBarsPadding()` CTAs with top-right `Skip`.

## Target Scope

Apply to: $ARGUMENTS

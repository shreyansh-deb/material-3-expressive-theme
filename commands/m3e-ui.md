---
description: "Build or overhaul Material 3 Expressive screens and components (borderless tonal Bento cards, Haze or CSS backdrop-filter glass dock, 100% solid opaque modal sheets with blurred backdrop, organic scalloped shapes, wavy progress, tactile switches, 3-col permission rows, 120fps motion, and scroll-safe hold gestures). Trigger via /m3e-ui or when building/styling screens."
---

# /m3e-ui — Expressive Bento Screens, Glass & Components

Apply this workflow to whatever screen, component, sheet, or layout the user asks to design, build, or overhaul. If `material-3-expressive-theme` is installed alongside this skill, consult [glass-sheets-and-components.md](skills/material-3-expressive-theme/references/glass-sheets-and-components.md) and [motion-gestures-and-sound.md](skills/material-3-expressive-theme/references/motion-gestures-and-sound.md) for full Kotlin snippets.

## Steps

1. **Kill Boxy Borders & Slop Wireframes:**
   - Cards `24.dp–28.dp` radius with generous `20.dp–24.dp` padding, zero `1.dp` grey outlines, borderless diagonal tonal gradients (`TonalBentoCard`) + `8%` corner-bleeding organic watermarks, and concentric translucent `ScallopedHaloBadge` rings (`10%` outer, `20%` inner).
   - Zero Unicode emojis (use `Icons.Rounded` / SVG vectors inside tinted circles or organic badges) and zero internal dev jargon (`Phase`, `Room`, `KSP`, `In-Memory`, `Developer Tools`, lorem ipsum).

2. **Window-Aware `Haze` Glass vs. Solid Opaque Modal Sheets:**
   - **In-Window Floating UI Only** (Floating Bottom Dock, detached `56.dp` FAB, floating snackbar, top utility pills): place **strictly ONE** `Modifier.hazeSource` on each tab's root scrollable `LazyColumn`. Support `SOLID` (`1.0f`), `FROSTED` (`22.dp` blur, `0.78f` tint, `1.dp` vertical specular rim `White 18% -> 4%`), and `TRANSPARENT` (`14.dp` blur, `0.52f` tint, `White 24% -> 6%` rim), disabling live blur below API 31 or in `LITE` mode. On Web use `backdrop-filter: blur(...)` + `inset 0 1px 0`.
   - **All `ModalBottomSheet` & `Dialog` Containers MUST Be 100% Opaque (`alpha = 1.0f`):** Set `containerColor = colors.sheetContainer` and `scrimColor = Color.Black.copy(alpha = 0.62f)` with **zero Haze/translucency** (prevents background bleed-through across OS `DialogWindow` boundaries). Animate `Modifier.blur(14.dp)` (`tween(200)`) onto the root screen container behind open sheets on API 31+ (`!LITE`).

3. **Build Signature M3E Controls:**
   - **Organic Shapes (`Shapes.kt`):** C1-continuous midpoint quadratic spline `ScallopedCookieShape(lobes = 8)`, `FourLeafCloverShape`, `RoundedPentagonShape` used sparingly for active swatches, halos, and watermarks.
   - **`FloatingAdaptiveDock`:** Detached `64.dp` `CircleShape` pill (`120.dp–128.dp` list bottom clearance), active tab inside a full `CircleShape` accent pill (never boxy rectangles), supporting `PILL`, `ICONS_ONLY`, `LABELED`, `SHAPE_SHIFT`, and live `0.85f–1.15f` scale. Keep multi-option segmented controls inside full-width cards or sheets so text never wraps onto 2 rows.
   - **`WavyProgressIndicator`:** Leaf-isolated `Canvas` sine wave + end-cap dot + flat trailing track with `remember { Path() }` reuse so parent cards never recompose.
   - **`ExpressiveSnackbar` & `ExpressiveSwitch`:** Royal indigo `#474ED1` floating snackbar with left scalloped badge + dark translucent action pill + `X`; pill toggle showing `Check` ON vs `Close` OFF inside the spring-animated thumb.

4. **Enforce 120fps Performance & Low-Friction UX:**
   - Request peak display refresh rate (`preferredDisplayModeId`) when `performanceMode != LITE`; wrap dock navigation in direction-aware `AnimatedContent` (`170ms–200ms`); keep scale/translation animations inside `Modifier.graphicsLayer { ... }`; give every `LazyColumn` stable `key`, `contentType`, and `Modifier.animateItem`.
   - Use **3-second scroll-safe hold gestures** (`pointerInput` cancelling above `touchSlop` with `500ms` ticks and inline quick-tap micro-hint) on high-commitment completions; auto-derive obvious context (e.g. `Morning`/`Afternoon`/`Evening`/`Night` from picked time); format permissions as crisp 3-column rows (`40.dp` icon circle, `weight(1f)` title + plain-English reason, single-line `Grant`/`Granted` pill); keep `Skip` top-right + scrollable body (`weight(1f)`) + `navigationBarsPadding()` CTAs on onboarding.

5. **Verify:** Check Light/OLED contrast, sheet opaqueness over blurred screens, dock blur while scrolling, single-line segmented controls, and zero Compose `LazyColumn` scroll hijacking.

## Target Scope

Apply to: $ARGUMENTS

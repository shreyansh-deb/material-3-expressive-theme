---
name: material-3-expressive-theme
description: >-
  Design and build Material 3 Expressive Android and web interfaces featuring borderless tonal Bento
  cards, 5 animated theme modes (OLED to Light), live frosted and transparent glass, Plus Jakarta
  Sans tabular typography, distinct procedural tactile audio synced with haptics, and 120fps fluid
  motion. Use whenever creating, styling, auditing, or overhauling an Android Jetpack Compose or
  web UI, theme engine, design system, component library, screen layout, floating dock, modal
  sheet, adaptive icon, splash screen, or Glance widget where polished physical craft and zero
  generic AI-slop templates are required.
---

# Material 3 Expressive Theme — Complete System Reference

Self-contained engineering & design specification for building flagship Material 3 Expressive
(M3E) interfaces across Native Android (Kotlin + Jetpack Compose) and Web/HTML that feel warm,
physical, calm, and responsive at 120fps with zero generic AI-slop wireframes.

---

## 1. Strict Visual Rules & Anti-Patterns (Never Violate)

1. **Kill Boxy Card Borders:** NEVER draw `1.dp` grey outlines around every card. Rely on subtle
   surface tonal layering (`canvas` → `card` → `elevated` → `nestedPill`) and borderless diagonal
   tonal Bento gradients with `8%` bleeding bottom-right corner watermarks.
2. **Zero Monochrome/Robotic Overuse:** NEVER use `FontFamily.Monospace` anywhere in the app.
   NEVER use all-caps monospace labels on subtitles or headers. Use curated geometric sans-serif
   Google Fonts in sentence case with generous `20.dp–24.dp` card padding, applying
   `fontFeatureSettings = "tnum"` ONLY on numeric metrics, timers, counts, and percentages.
3. **Zero Unicode Emojis:** Use `androidx.compose.material:material-icons-extended` (`Icons.Rounded`
   and `Icons.AutoMirrored.Rounded`) inside tinted circles or organic badges for every icon across
   UI strings, chips, buttons, and headers.
4. **Zero Developer Jargon or Slop Templates:** Never expose `"Phase 1/2/3/4"`, `"Room"`, `"KSP"`,
   `"In-Memory"`, `"Test Synth"`, `"UsageStatsManager"`, `"Developer Tools"`, or placeholder lorem
   ipsum in any user-facing copy, cards, or onboarding screens. Keep only clean consumer actions
   (e.g., a subtle `Replay Tutorial` row inside Settings).
5. **100% Dynamic Theme & Full Light-Mode Parity:** NEVER hardcode dark inks, `#FFFFFF` text on light
   cards, or static dark containers. Every card, icon, pill, preview card, and bottom sheet must read
   cleanly from `MaterialTheme.colorScheme` and your extended `CompositionLocal` colors across all 5
   modes (`OLED`, `Dark`, `Dusk`, `Light`, `System`).
6. **Clean Sliders & Segmented Pills:** NEVER wrap a segmented pill control onto two messy lines.
   Keep segmented controls on one crisp `CircleShape` row (`Modifier.weight(1f)`, `maxLines = 1`),
   or open a dedicated sheet if options won't fit on one line.

---

## 2. Dependencies & Gradle Baseline

```toml
[versions]
composeBom = "2024.12.01"
haze = "1.5.2"
coreSplashscreen = "1.0.1"
glance = "1.1.1"
```

```kotlin
implementation(platform(libs.androidx.compose.bom))
implementation(libs.androidx.compose.material3)
implementation(libs.androidx.compose.material.icons.extended)
implementation(libs.androidx.compose.ui.text.google.fonts)
implementation(libs.dev.chrisbanes.haze)
implementation(libs.dev.chrisbanes.haze.materials)
implementation(libs.androidx.core.splashscreen)
implementation(libs.androidx.glance.appwidget)
implementation(libs.androidx.glance.material3)
```

---

## 3. Complete 5-Mode Color System, Accents & Tonal Bento Palette

### 3.1 Five Theme Modes (`OLED` Default)
- `SYSTEM` resolves dynamically via `isSystemInDarkTheme()` (`DARK` when dark, else `LIGHT`).
- `isDark = resolvedMode != ThemeMode.LIGHT`.

| Extended Token | `LIGHT` | `DUSK` | `DARK` | `OLED` *(Default)* |
| :--- | :--- | :--- | :--- | :--- |
| `canvas` | `#F8F8FC` | `#191926` | `#121216` | `#000000` |
| `card` | `#ECECF4` | `#242436` | `#1E1E26` | `#14141C` |
| `elevated` | `#FFFFFF` | `#2E2E44` | `#282834` | `#1C1C26` |
| `nestedPill` | `#E0E2F0` | `#34344D` | `#2D2D3C` | `#1E1E28` |
| `sheetContainer` *(100% opaque)* | `#F2F2F8` | `#242436` | `#1E1E26` | `#16161F` |
| `sheetField` *(100% opaque)* | `#E4E4EE` | `#303046` | `#282834` | `#20202C` |
| `onCanvas` / `onSurface` | `#141526` | `#EFEFFE` | `#F2F2FA` | `#F5F5FD` |
| `onSurfaceVariant` | `#4D5170` | `#B0B3D1` | `#A8AAC2` | `#A6A8C0` |
| `hairline` *(rare subtle hairline)* | `#0D181A45` | `#14B4B8FF` | `#0FFFFFFF` | `#0AFFFFFF` |

### 3.2 Five Curated Accent Palettes + Material You (`API 31+`)

| Palette | `darkPrimary` | `darkOnPrimary` | `darkPrimaryCtr` | `darkOnCtr` | `lightPrimary` | `lightOnPrimary` | `lightPrimaryCtr` | `lightOnCtr` | `secondary` | `promo` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ORION` *(Default)* | `#B4B8FF` | `#181A45` | `#4347C7` | `#ECEEFF` | `#4347C7` | `#FFFFFF` | `#DDE0FF` | `#181A45` | `#9EA3F5` | `#5E1B75` |
| `OCEAN` | `#7CC6FE` | `#0B2239` | `#1A365D` | `#DFF1FF` | `#145FA0` | `#FFFFFF` | `#D6ECFF` | `#0B2239` | `#64B5F6` | `#1E3A7A` |
| `FOREST` | `#78D696` | `#0B2616` | `#183D2B` | `#DCFCE7` | `#1D7442` | `#FFFFFF` | `#D6F5E1` | `#0B2616` | `#69C688` | `#1A5C52` |
| `SUNSET` | `#F4A582` | `#33150C` | `#4A2525` | `#FFE9DF` | `#B84E2C` | `#FFFFFF` | `#FFE2D6` | `#33150C` | `#EB9872` | `#5C4317` |
| `ROSE` | `#F7B8CC` | `#360E1D` | `#4A1C2E` | `#FFE6EF` | `#B03462` | `#FFFFFF` | `#FFDFEA` | `#360E1D` | `#ECA1BA` | `#6B1F35` |

- **Semantic Accents:**
  * `Lime` `#C6FF66` (`onLime` `#141A08`) — Dark-mode `tertiary` and `ALARM` tier / goal-met highlights.
  * `Emerald` `#246D48` (`onEmerald` `#D6FFE8`) — Light-mode `tertiary`, completed icon fills, and active shield status pills.
  * `Coral` `#FF5C77` (`onCoral` `#2B0710`) — Destructive delete icons and `LOCKDOWN` tier accent.
  * `SnackbarIndigo` `#474ED1` — Detached ExpressiveSnackbar shell.
- **Dynamic Material You Override Rule (`Build.VERSION.SDK_INT >= S`):**
  Call `dynamicDarkColorScheme(context)` / `dynamicLightColorScheme(context)` AND `.copy(...)` ALL
  surface tokens (`background`, `onBackground`, `surface`, `onSurface`, `surfaceVariant`,
  `onSurfaceVariant`, `surfaceContainerLowest`, `surfaceContainerLow`, `surfaceContainer`,
  `surfaceContainerHigh`, `surfaceContainerHighest`, `outline`, `outlineVariant`, `error`,
  `onError`) from the active `ThemeMode` surface bundle so OLED stays pure `#000000` black and
  Dusk stays `#191926` indigo-charcoal.

### 3.3 Tonal Bento Surface Pairs (Dark Gradients & Light Pastels)
Fill featured hero cards, Settings Bento tiles, Onboarding highlights, and Intro guides with
`Brush.linearGradient(listOf(spec.start, spec.end))`:

| Tone | Dark `start -> end` | Dark `onCtr` / `subtle` | Dark `pill` / `onPill` | Light `start -> end` | Light `onCtr` / `subtle` | Light `pill` / `onPill` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ROYAL_BLUE` | `#1E3A7A` → `#162C5E` | `#FFFFFF` / `#C8D8FF` | `#B4B8FF` / `#181A45` | `#DDE2FF` → `#CFD6FF` | `#141B4D` / `#374285` | `#4347C7` / `#FFFFFF` |
| `PLUM` | `#5E1B75` → `#48145C` | `#FFFFFF` / `#EBCBF7` | `#B4B8FF` / `#181A45` | `#F0DCFA` → `#E5C8F5` | `#360E47` / `#613178` | `#5E1B75` / `#FFFFFF` |
| `TEAL` | `#1A5C52` → `#12443D` | `#FFFFFF` / `#BCEEE5` | `#78D696` / `#0B2616` | `#D0EFE8` → `#BFE6DD` | `#0B2E29` / `#235950` | `#1A5C52` / `#FFFFFF` |
| `BRONZE` | `#5C4317` → `#45310E` | `#FFFFFF` / `#F6DEB0` | `#C6FF66` / `#141A08` | `#F8E7CA` → `#F1DAB2` | `#382609` / `#6B4C19` | `#5C4317` / `#FFFFFF` |
| `ROSE` | `#6B1F35` → `#501526` | `#FFFFFF` / `#FFD1DF` | `#F7B8CC` / `#360E1D` | `#FADBE5` → `#F4C8D6` | `#420E20` / `#752942` | `#6B1F35` / `#FFFFFF` |

### 3.4 `220ms` Theme & Palette Morph Animation
When `animateTheme = !disableAnimations && performanceMode != PerformanceMode.LITE`:
- Animate every `ColorScheme` token (`primary`..`outlineVariant`), every extended surface token, and
  every `TonalBentoSpec` color via `animateColorAsState(target, tween(220, FastOutSlowInEasing))`.
- Sync system status/nav bar icon luminance cleanly via `SideEffect` without recreating the Activity:
  ```kotlin
  val insetsController = WindowCompat.getInsetsController(window, view)
  insetsController.isAppearanceLightStatusBars = !isDark
  insetsController.isAppearanceLightNavigationBars = !isDark
  ```

---

## 4. Typography System (Real Google Fonts + Local TTFs + Tabular `tnum`)

### 4.1 Real Downloadable Google Fonts + Offline Fallback Bundle
Never rely solely on Google Fonts alone (offline/cold launch flashes system Roboto) OR local TTFs
without certs. Combine BOTH inside each `FontFamily(...)`!

1. Create `res/values/font_certs.xml` (template bundled at [font_certs.xml](./resources/font_certs.xml)) containing `@array/com_google_android_gms_fonts_certs`
   (`com_google_android_gms_fonts_certs_dev` and `com_google_android_gms_fonts_certs_prod` AOSP
   certificates for `com.google.android.gms.fonts`).
2. Bundle local weights (`regular`, `medium`, `semibold`, `bold`) in `res/font/` for:
   - **`PLUS_JAKARTA`** *(Default)*: `GoogleFont("Plus Jakarta Sans")` + `plus_jakarta_{regular,medium,semibold,bold}.ttf`
   - **`OUTFIT`**: `GoogleFont("Outfit")` + `outfit_{regular,medium,semibold,bold}.ttf`
   - **`SPACE_GROTESK`**: `GoogleFont("Space Grotesk")` + `space_grotesk_{regular,medium,semibold,bold}.ttf`
   - **`SYSTEM`**: `FontFamily.SansSerif`
3. Example hybrid `FontFamily`:
   ```kotlin
   private val provider = GoogleFont.Provider(
       providerAuthority = "com.google.android.gms.fonts",
       providerPackage = "com.google.android.gms",
       certificates = R.array.com_google_android_gms_fonts_certs,
   )
   val plusJakartaFontFamily = FontFamily(
       androidx.compose.ui.text.googlefonts.Font(GoogleFont("Plus Jakarta Sans"), provider, FontWeight.Normal),
       androidx.compose.ui.text.googlefonts.Font(GoogleFont("Plus Jakarta Sans"), provider, FontWeight.Medium),
       androidx.compose.ui.text.googlefonts.Font(GoogleFont("Plus Jakarta Sans"), provider, FontWeight.SemiBold),
       androidx.compose.ui.text.googlefonts.Font(GoogleFont("Plus Jakarta Sans"), provider, FontWeight.Bold),
       Font(R.font.plus_jakarta_regular, FontWeight.Normal),
       Font(R.font.plus_jakarta_medium, FontWeight.Medium),
       Font(R.font.plus_jakarta_semibold, FontWeight.SemiBold),
       Font(R.font.plus_jakarta_bold, FontWeight.Bold),
   )
   ```

### 4.2 Type Scale & Global Text Scaling (`0.85f..1.20f`)
Clamp user `fontScale` to `0.85f..1.20f` and scale every `fontSize` and `lineHeight`:
- `displayLarge`: `40.sp` / `46.sp` LH, `Bold`, `-0.5.sp` tracking
- `displaySmall`: `31.sp` / `37.sp` LH, `Bold`, `-0.45.sp` tracking *(Screen Headers)*
- `headlineLarge`: `27.sp` / `33.sp` LH, `Bold`, `-0.4.sp` tracking
- `headlineMedium`: `22.sp` / `28.sp` LH, `SemiBold`, `-0.3.sp` tracking *(Sheet Titles)*
- `headlineSmall`: `19.sp` / `25.sp` LH, `SemiBold`, `-0.2.sp` tracking
- `titleLarge`: `18.sp` / `24.sp` LH, `SemiBold`, `-0.2.sp` tracking *(Card Hero Titles)*
- `titleMedium`: `15.5.sp` / `21.sp` LH, `SemiBold`, `-0.1.sp` tracking
- `titleSmall`: `13.5.sp` / `18.sp` LH, `Medium`, `0.sp`
- `bodyLarge`: `15.sp` / `22.sp` LH | `bodyMedium`: `13.5.sp` / `19.sp` LH | `bodySmall`: `12.sp` / `17.sp` LH
- `labelLarge`: `14.sp` / `18.sp` LH `SemiBold` | `labelMedium`: `12.5.sp` / `16.sp` LH `Medium` | `labelSmall`: `11.sp` / `14.sp` LH `Medium`

### 4.3 Tabular Numerals (`tnum`) Helper
Use ONLY the active geometric font family with `fontFeatureSettings = "tnum"` so animated counters,
steps (`2 / 5`), ml metrics, clock readouts, percentages, and countdowns never jitter horizontally:
```kotlin
fun tabularMetricStyle(
    fontFamily: FontFamily,
    sizeSp: Float = 14f,
    fontScale: Float = 1.0f,
    weight: FontWeight = FontWeight.SemiBold,
    letterSpacingSp: Float = -0.2f,
): TextStyle = TextStyle(
    fontFamily = fontFamily,
    fontWeight = weight,
    fontSize = (sizeSp * fontScale.coerceIn(0.85f, 1.20f)).sp,
    letterSpacing = letterSpacingSp.sp,
    fontFeatureSettings = "tnum",
)
```

---

## 5. Haze Real-Time Glass vs. Solid Opaque Modal Sheets (Background Bleed Fix)

### 5.1 Why ModalBottomSheet Bleeds Through & The Exact Fix
Android's `ModalBottomSheet` and `Dialog` render inside a separate OS `DialogWindow` layered over
the Activity window. Applying `Modifier.hazeEffect(...)` or semi-transparent `alpha < 1f` to a
sheet CANNOT blur the Activity behind it—instead, underlying cards, text, and dock icons bleed
straight through form inputs and pills.

**Mandatory Separation Architecture:**
1. **Modal Bottom Sheets & Dialogs MUST BE 100% SOLID OPAQUE (`alpha = 1.0f`):**
   - `containerColor = colors.sheetContainer` (`#16161F` OLED, `#1E1E26` Dark, `#242436` Dusk,
     `#F2F2F8` Light — zero Haze, zero translucency).
   - Inner form fields & option cards use `colors.sheetField` (`#20202C` OLED, `#282834` Dark,
     `#303046` Dusk, `#E4E4EE` Light — zero translucency).
   - Set `scrimColor = Color.Black.copy(alpha = 0.62f)`.
2. **Blur the Underlying Root Activity Screen Behind Open Sheets:**
   - Track `isAnySheetOpen: Boolean` across all Activity sheets (`showHabitSheet || isChildSheetOpen`).
   - Animate backdrop blur on Android 12+ (`!LITE`):
     ```kotlin
     val backgroundBlurRadius by animateDpAsState(
         targetValue = if (
             isAnySheetOpen &&
             Build.VERSION.SDK_INT >= Build.VERSION_CODES.S &&
             preferences.performanceMode != PerformanceMode.LITE
         ) 14.dp else 0.dp,
         animationSpec = tween(durationMillis = if (preferences.disableAnimations) 0 else 200),
         label = "sheet_backdrop_blur",
     )
     // Apply to the Activity's root screen container BEFORE any ModalBottomSheet:
     val rootBlurModifier = if (backgroundBlurRadius > 0.dp) {
         Modifier.blur(radius = backgroundBlurRadius, edgeTreatment = BlurredEdgeTreatment.Rectangle)
     } else {
         Modifier
     }
     ```
   - This makes the entire underlying screen blur smoothly into a frosted backdrop while the modal
     sheet stays razor-sharp, high-contrast, and 100% opaque.

### 5.2 Real-Time `Haze` Glass for In-Window Floating Surfaces Only
Use `Haze` **only** on floating elements inside the same Activity window sharing `LocalCadenceHazeState`:
1. `FloatingAdaptiveDock`
2. Detached `+` Floating Action Button (`56.dp`, `CircleShape`, `padding(end = 20.dp, bottom = 94.dp)`,
   dodges snackbars via `graphicsLayer { translationY = -fabLiftState.value.toPx() }`)
3. Detached `ExpressiveSnackbar` (`#474ED1` tinted glass)
4. Top-right utility pills (Theme switcher pill, `?` guide button, `+ New Rule` pill)

- **Single `hazeSource` Rule:** Apply **only ONE** `Modifier.hazeSource(state = hazeState, key = "<tab>")`
  on the root `LazyColumn` of each active tab. Never nest `hazeSource` modifiers.
- **Exact `GlassStyle` Parameters (220ms `FastOutSlowInEasing` animated tint/rim):**

| Style | Live Blur (`SDK >= S && !LITE`) | Surface Tint Alpha | Fallback Alpha (`SDK < S` / No Haze) | `1.dp` Vertical Specular Rim Brush (Top → Bottom) | `noiseFactor` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `SOLID` | Disabled (`background`) | `1.0f` | `1.0f` | Transparent | `0f` |
| `FROSTED` *(Default)* | `22.dp` | `0.78f` | `0.90f` | `White 18%` → `White 4%` | `0.05f` |
| `TRANSPARENT` | `14.dp` | `0.52f` | `0.76f` | `White 24%` → `White 6%` | `0.02f` |

- Always check `blurEnabled = Build.VERSION.SDK_INT >= Build.VERSION_CODES.S && motion.performanceMode != PerformanceMode.LITE` inside `.hazeEffect(state, style) { blurEnabled = ... }`.
- **Web / HTML Glass & Theme Parity:** Map all 5 modes (`oled`, `dark`, `dusk`, `light`, `system`
  via `prefers-color-scheme`) to CSS custom properties with `220ms cubic-bezier(0.4, 0, 0.2, 1)`
  transitions, apply `backdrop-filter: blur(22px)` (`FROSTED`, `0.78` alpha) or `blur(14px)`
  (`TRANSPARENT`, `0.52` alpha) plus `inset 0 1px 0 rgba(255,255,255,0.22)` top rim on floating
  bars, keep overlays opaque over a blurred root wrapper, and set `font-variant-numeric: tabular-nums; font-feature-settings: "tnum";` on metrics.

---

## 6. Expressive Organic Shapes & Signature Component Specs

### 6.1 Organic Shapes (`Shapes.kt`)
- Standard shapes: `extraSmall = 12.dp`, `small = 16.dp`, `medium = 24.dp`, `large = 28.dp`, `extraLarge = 32.dp`; Pills/Chips/Docks = `CircleShape`.
- **`ScallopedCookieShape(lobes = 8, depthFraction = 0.095f..0.12f)`** and **`FourLeafCloverShape(depthFraction = 0.145f)`**:
  Harmonic polar curve `r(theta) = maxR * (1 - d + d * cos(lobes * (theta - phase)))` sampled across
  `steps = (lobes * 18).coerceAtLeast(72)` and connected via **midpoint quadratic Bezier splines**
  (`path.quadraticTo(curr.x, curr.y, mid.x, mid.y)`) for C1-continuous silky lobes (`phase = 0` for
  scalloped cookie, `phase = PI / 4` with `lobes = 4` for 4-leaf clover).
- **`RoundedPentagonShape(cornerRadiusRatio = 0.24f)`**:
  5 regular vertices interpolated by `t = ratio` inward along adjacent edges and rounded with `quadraticTo`.
- **Usage Restraint:** Reserve organic shapes for active palette swatches, `ScallopedHaloBadge` cores/halos,
  snackbar icon badges, active `SHAPE_SHIFT` dock badges, active weekday pills, and `8%` card watermarks.

### 6.2 `TonalBentoCard` & `SurfaceBentoCard` Watermarks & Halos
- **Card Watermark:** Bottom-right `144.dp` (hero) / `120.dp` (surface) clipped organic shape offset
  by `(34.dp, 34.dp)` / `(30.dp, 30.dp)` at `White 8%` (`isDark`) or `spec.onContainer 7%` (`!isDark`),
  plus optional subtle `110.dp` `2.dp` stroke ring on hero cards.
- **`ScallopedHaloBadge`:** Three concentric layers centered together:
  1. Outer `ScallopedCookieShape(8, 0.10f)` at `badgeSize + 18.dp`, `haloColor.copy(alpha = 0.10f)`.
  2. Inner `ScallopedCookieShape(8, 0.10f)` at `badgeSize + 9.dp`, `haloColor.copy(alpha = 0.20f)`.
  3. Core `badgeSize` (`44.dp–46.dp`, or `86.dp` on fullscreen Lockdown/Shield overlays) filled with `badgeColor` + centered crisp rounded icon (`20.dp–21.dp`, `38.dp` on overlays).

### 6.3 `FloatingAdaptiveDock` (`64.dp` Base Height, Scaled `0.85f..1.15f`)
- Container: Detached bottom `CircleShape` (`padding(16.dp, 12.dp)` + `navigationBarsPadding()`),
  `shadow(14.dp SOLID / 18.dp FROSTED / 10.dp TRANSPARENT)` + `cadenceGlassSurface`. Screen lists
  use `contentPadding(bottom = 128.dp)` so cards scroll cleanly behind and clear the dock.
- Active Tab Pill: Full `CircleShape` (never rectangular!) using `MaterialTheme.colorScheme.primary`
  (`#B4B8FF` in OLED Orion) with `onPrimary` (`#181A45`) icon/text in dark modes, and
  `primaryContainer` / `onPrimaryContainer` in Light mode, animated with `snappyDockSpring()`.
- 4 Dock Styles:
  * `PILL`: Active item expands horizontally (`expandHorizontally + fadeIn`) showing icon + label.
  * `ICONS_ONLY`: Crisp `(48f * scale).dp` circular pill per tab.
  * `LABELED`: Compact pill halo behind icon + tiny always-visible label underneath.
  * `SHAPE_SHIFT`: Organic alternating `ScallopedCookieShape` / `FourLeafCloverShape` badge rotating
    `22.5f°` with spring scale `0.88f -> 1f` when selected.

### 6.4 `ExpressiveSnackbar`, `ExpressiveSwitch` & `WavyProgressIndicator`
- **`ExpressiveSnackbar`:** `CircleShape` `#474ED1` floating glass pill (`autoDismissMs = 4200L`),
  entering/exiting with `slideInVertically(initialOffsetY = it/2) + fadeIn(150ms) + scaleIn(0.94f)`.
  Left `38.dp` scalloped `#DCE0FF` badge + `#22277A` icon, white `bodyMedium`, dark translucent
  `#52090B2E` `CircleShape` `Undo` pill, and `X` dismiss button.
- **`ExpressiveSwitch`:** `54.dp x 32.dp` pill; `1.5.dp` `onSurfaceVariant 42%` border only when OFF;
  thumb animates diameter `18.dp <-> 24.dp` and `offsetX` `7.dp <-> 26.dp` via `expressiveSpring()`,
  crossfading `Icons.Rounded.Close` (`12.dp`) vs `Icons.Rounded.Check` (`15.dp`) inside the thumb.
- **`WavyProgressIndicator`:**
  - Dual overloads: `progress: Float?` (spring-smoothed / indeterminate flowing segment `0.42f` width
    with sinusoidal edge tapering `sin(PI * localFrac)`) AND `progressState: State<Float>` (zero-lag
    direct read inside `Canvas` for 120fps hold gestures).
  - Determinate geometry: Active sine wave (`amplitude = 4.5.dp..5.dp`, `wavelength = 26.dp`,
    `phase` animated over `1750ms` normal / `2600ms LITE`) + end-cap dot (`strokePx * 0.85f` at `endY`)
    + gap (`strokePx * 1.4f`) + rounded flat track + trailing track endpoint dot (`strokePx * 0.45f`)
    + `tabularMetricStyle` percentage readout. Reuse a single `remember { Path() }` (`stepPx = 2f`,
    `4f` in `LITE`) strictly inside the leaf `Canvas` so parent cards never recompose!

### 6.5 `SettingsScreen`, `AppearanceSheet` & Low-Friction UX Patterns
- **`SettingsScreen`:** Header → **2x3 Quick Toggles Pill Grid** (`Theme`, `Sound`, `Haptics`, `Glass`,
  `Motion`, `Text` — 2 rows of 3 borderless tonal `CircleShape`/`20.dp` pills) → full-width tonal
  **Look & Feel** hero card (with 3-dot palette swatch preview + active theme/font summary) →
  full-width **Sound & Haptics** tonal card (`SoundProfile` single-row 3-way segmented pill + 4
  interactive SFX test pills + volume slider) → **Performance & Motion** Bento card (with
  `ExpressiveSwitch` + modal sheet for `Auto | Lite | Balanced | Boost`) → clean grouped card
  (`Permissions & Reliability`, `Replay Tutorial`, `Reset Preferences`).
- **`AppearanceSheet` (100% solid opaque):**
  1. Horizontal row of **Miniature Wireframe Theme Mode Cards** (`86.dp` wide, `66.dp` mini preview
     rendering each mode's exact `wireCanvas`, accent header strip, `wireCard`, and 3-dot `wirePill`!)
  2. **Accent Palette Scalloped Swatches** (`46.dp` circle turning `ScallopedCookieShape(8, 0.12f)`
     with centered checkmark when active) + **Dynamic Material You** switch row.
  3. **Typography Live Preview Pills** (`2x2` grid showing `"Plus Jakarta"`, `"Outfit"`, `"Space Grotesk"`,
     `"System"`, each rendering `"12:30 • 85%"` in its own actual `FontFamily` with `"tnum"`!).
  4. **Dock Style Visual Mockups** (`2x2` mini dock diagrams) + **3-Way Glass Style Segmented Pill**
     (`Solid` | `Frosted` | `Transparent` with live 1-line description).
  5. **Dock Size (`85%–115%`, `5` steps / `0.05f` snaps) & Text Scale (`85%–120%`, `6` steps / `0.05f`
     snaps) Expressive Sliders** firing `playDetentTick()` on step change.
- **Auto-Derive Obvious Inputs:** Infer contextual groupings automatically from primary inputs
  (e.g., resolve `Morning` / `Afternoon` / `Evening` / `Night` buckets directly from a picked time
  inside a subtle non-interactive readout pill next to the time) instead of cluttering forms with
  duplicate manual period chips.
- **Clean 3-Column Permission Rows:** Render permissions using `[40.dp tinted Rounded-icon circle]`
  → `[Modifier.weight(1f) title + brief plain-English reason]` → `[fixed-width single-line Grant /
  Granted pill]`. Never wrap secondary tag chips beside titles.
- **Skippable Onboarding Viewport Layout:** Keep an always-visible `Skip` pill in the top-right
  corner on every page, place scrollable body content inside `Modifier.weight(1f)`, and keep pager
  indicators + bottom CTAs inside a separate `navigationBarsPadding()` footer column so buttons never
  overlap page content.

---

## 7. 120fps Motion Engine & Scroll-Safe High-Friction Gestures

### 7.1 Peak Display Refresh Rate (`120 Hz` / `144 Hz`)
In `MainActivity`, whenever `performanceMode` changes (when `!= PerformanceMode.LITE`), match
`activeDisplay.supportedModes` with `physicalWidth == currentMode.physicalWidth && physicalHeight == currentMode.physicalHeight`
and set `window.attributes.preferredDisplayModeId` to `.maxByOrNull { it.refreshRate }?.modeId ?: 0`.

### 7.2 Fast Spring Specs & Screen Transitions (`AnimatedContent`)
- `expressiveSpring()`: `DampingRatioMediumBouncy`, `StiffnessMediumLow` (`LITE`/`disableAnimations`: `NoBouncy`, `StiffnessHigh`).
- `snappyDockSpring()`: `DampingRatioLowBouncy`, `StiffnessMedium`.
- **Onboarding → Main:** `fadeIn(tween(220, FastOutSlowInEasing)) + scaleIn(0.96f)` vs `fadeOut(tween(150, LinearOutSlowInEasing))`.
- **Dock Tab Shared-Axis:** `direction = if (target > initial) 1 else -1`; Enter = `fadeIn(tween(170)) + slideInHorizontally(tween(200)) { (it * 0.05f * direction).toInt() } + scaleIn(0.975f, tween(200))`; Exit = `fadeOut(tween(110)) + slideOutHorizontally(tween(140)) { (-it * 0.03f * direction).toInt() }`.

### 7.3 Zero-Jank Scroll & Recomposition Isolation
- Every `LazyColumn`/`LazyRow` MUST supply unique `key`, typed `contentType`, and
  `Modifier.animateItem(tween(180), spring(DampingRatioNoBouncy, StiffnessMediumLow), tween(140))`.
- Hoist one `rememberLazyListState()` per top-level tab in `MainActivity`.
- Defer press scale (`Modifier.tactilePressScale` → `0.97f` via `graphicsLayer { val s = scaleState.value; scaleX = s; scaleY = s }`),
  hold progress sweeps (`.drawBehind { ... }`), and FAB vertical dodge (`translationY`) to the draw layer.
- Annotate UI models & states `@Immutable` / `@Stable`; compute scroll/hold booleans via `derivedStateOf`.

### 7.4 Scroll-Safe Hold-to-Complete Gesture (Accidental Tap Protection)
Never mark habits complete or dismiss locks on accidental single taps in scrollable lists:
1. Pass `onClick = null` on card containers (`MorphingIntervalHeroCard` & `TodayHabitCard`), reserving
   explicit buttons for `+1 Glass` / `-` / `Reset` or `Undo`.
2. Key `pointerInput(habit.id)` ONLY on immutable ID (wrap state/callbacks in `rememberUpdatedState`
   so mid-hold state flips don't restart the gesture).
3. Inside `awaitEachGesture`:
   - `val down = awaitFirstDown(requireUnconsumed = false); if (down.isConsumed) return@awaitEachGesture`
   - Never call `change.consume()` so `LazyColumn` scroll receives every drag event smoothly.
   - Track `SystemClock.uptimeMillis()` and `startPos = down.position`. Loop `awaitPointerEvent(PointerEventPass.Main)` and cancel immediately (`isHolding = false`) if `event.changes.any { it.isConsumed }`, pointer lifts (`!change.pressed`), or `(change.position - startPos).getDistance() > touchSlop || change.positionChange().getDistance() > touchSlop`.
   - Drive progress `0f -> 1f` inside `LaunchedEffect(isHolding, holdGestureNonce)` via wall-clock
     `withFrameNanos` (immune to system Animator Duration Scale = 0) into `Animatable(0f).snapTo(progress)`
     with `500ms` ticks (`playDetentTick()`). Spring cleanly back to `0f` via `expressiveSpring()` if released early.
   - Completed rows protect against accidental unchecking (`1.5s` hold OR explicit compact `Undo` icon button).
   - Quick taps (`!cancelledByScrollOrChild && !holdHandled && elapsedMs < 350L`) play `playSoftTap()`
     and swap subtitle via `AnimatedContent` to `"Hold 3s to complete"` (or `"Hold 1.5s or tap Undo"`) for `1,600ms`.

---

## 8. Procedural Tactile Audio & Synced Haptics (`SoundPool` + `HapticsEngine`)

Zero external `.mp3`/`.ogg` assets. Standard `AudioTrack` clicks/drops silently on some devices or
gets muted by system touch-sound toggles; pre-synthesized cached WAVs in `SoundPool` (`USAGE_MEDIA`)
guarantee warm, crisp, soothing feedback on every phone speaker.

### 8.1 Audio Pipeline & Pitfall Fixes
1. **Cache Directory Versioning:** Write `.wav` files on `Dispatchers.IO` into a versioned cache folder
   (e.g. `cacheDir/sfx_v4/`) and delete old cache dirs on startup so DSP tuning changes take effect
   immediately on upgrade without stale cached WAVs.
2. **Valid 44-Byte RIFF/WAVE Header + `44,100 Hz` 16-bit Mono PCM:**
   `"RIFF"`, `36 + dataBytes`, `"WAVEfmt "`, `16` (PCM), `1` (PCM format), `1` (mono), `44100`,
   `88200` byteRate, `2` blockAlign, `16` bitsPerSample, `"data"`, `dataBytes`.
3. **Warm DSP Filtering & Envelopes (Zero Harsh Highs / Clicks):**
   - Keep fundamentals in the **mobile-speaker sweet spot (`360–920 Hz`)** so phone speakers project
     warm body without sub-300 Hz inaudibility or >3 kHz screech.
   - Smooth **raised-cosine Hann attack (`2–8ms`)** + **exponential decay** + **cosine release**.
   - Filter every buffer through a **2-pole Butterworth low-pass filter (`Q = 0.7071`)** tuned per
     sound bank, followed by a `4ms` post-filter tail fade, then normalize WAV peaks (`0.55..0.65`).
4. **Race-Free `SoundPool` Loading & Speaker Gain Curve:**
   - Configure `SoundPool.Builder().setMaxStreams(6)` with `AudioAttributes.USAGE_MEDIA` and
     `CONTENT_TYPE_SONIFICATION`.
   - Use `setOnLoadCompleteListener`: if a sound is tapped within `<= 450ms` before async load finishes,
     replay it immediately upon load completion so early taps are never dropped.
   - Default `soundVolume = 0.70f` and apply **`volume.pow(1.25f)`** (avoid `volume^2`, which crushes
     mid-low sliders into silence).
5. **Lockstep `HapticsEngine`:**
   Pair every sound trigger with synced `VibrationEffect` micro-haptics (and continue triggering
   haptics when `soundEnabled == false && hapticsEnabled == true`, using `VibrationEffect.createPredefined`
   on API 29+ and `createOneShot` / `createWaveform` fallbacks for API 26–28):
   - `TICK`: `EFFECT_TICK` (`10ms`, amp `55`)
   - `CLICK`: `EFFECT_CLICK` (`14ms`, amp `90`)
   - `DOUBLE_CLICK`: `EFFECT_DOUBLE_CLICK` (`0,14,44,18`ms double pulse, amps `95/145`)
   - `HEAVY_CLICK`: `EFFECT_HEAVY_CLICK` (`22ms`, amp `140`)

### 8.2 3 Acoustically Distinct WAV Banks & Interaction Triggers
Generate separate WAV banks per profile rather than tweaking playback rate on one sound:
- **`DROPLET` (Organic Water Acoustics — `2,200 Hz` 2-pole LPF):**
  Smooth exponential pitch glides (`380 Hz -> 880 Hz` upward bubble resonance for primary actions /
  droplet logs, `340 Hz -> 560 Hz` toggle ON, `520 Hz -> 310 Hz` toggle OFF).
- **`WOOD` (Bamboo / Marimba Percussion — `1,800 Hz` 2-pole LPF):**
  Combines a `4ms` band-passed noise mallet strike (`900 Hz – 1,400 Hz`), damped sine fundamental,
  and a `2.76x` marimba overtone at `0.22` amplitude with dry `35ms–65ms` decay and zero upward
  pitch sweep.
- **`GLASS` (Velvety Frosted Crystal — `2,900 Hz` 2-pole LPF):**
  Layered pure harmonics (`1.0x` + `2.42x` at `0.28` amplitude + `3.85x` at `0.10` amplitude) with
  a delicate `3ms` attack and airy `110ms–220ms` decay so tones stay warm and never metallic.

**7 Wired Interaction Triggers:**
1. `playSoftTap()` — cushioned tap, `TICK`.
2. `playToggle(isOn)` — distinct ON/OFF pair, `CLICK`.
3. `playTabSelect(index)` — subtle pentatonic progression across navigation tabs (`A4 / B4 / C#5 / E5`), `TICK`.
4. `playPrimaryAction()` — signature cue for primary pill CTAs & core logging actions, `CLICK`.
5. `playComplete()` — warm mid-register dual-tone bloom (`E5 -> B5` staggered `65ms`), `DOUBLE_CLICK`.
6. `playDetentTick()` — ultra-short slider notch / pager / `500ms` hold pulse (`16ms`), `TICK`.
7. `playUndoOrDelete()` — soft downward muted double-note cue, `TICK`.

**Profile Preview Rule:** Tapping a sound profile chip in Settings MUST synchronously update the
active `SoundProfile` inside the sound engine FIRST and immediately play that newly selected
profile's signature preview sound (never play the old generic tap sound).

---

## 9. Adaptive Icon, Pitch-Black Splash, Full-Screen Overlays & Glance Widgets

- **Adaptive Launcher Icon (`res/mipmap-anydpi-v26/ic_launcher{,_round}.xml`):**
  - Background (`ic_launcher_background.xml`): `108dp` vector with deep diagonal gradient `#0D0E1A -> #1E2154`
    and subtle `#334347C7` center radial glow.
  - Foreground (`ic_launcher_foreground.xml`): Centered `8`-lobe `#B4B8FF` scalloped emblem strictly
    within the `66dp` safe zone (`#26B4B8FF` outer halo + `#B4B8FF` emblem + `#181A45` geometric core motif).
  - Monochrome (`ic_launcher_monochrome.xml`): Single-channel `#FFFFFF` `fillType="evenOdd"` cutout for
    Android 13+ Material You themed icons.
- **Zero-Flash Splash Screen (`Theme.Cadence.Splash`):**
  Style parent `Theme.SplashScreen` (`windowSplashScreenBackground = #000000`,
  `windowSplashScreenAnimatedIcon = @drawable/ic_launcher_foreground`,
  `windowSplashScreenIconBackgroundColor = #0D0E1A`, `postSplashScreenTheme = @style/Theme.Cadence`).
  Call `val splash = installSplashScreen(); enableEdgeToEdge(); super.onCreate(...)` and hold splash via
  `splash.setKeepOnScreenCondition { !isPrefsReady }` until DataStore emits initial preferences.
- **Full-Screen Focus / Lockdown Takeovers & Overlays:**
  Pure pitch-black `#000000` background + subtle `Canvas` radial glow in the card's `toneSpec.start`,
  `ScallopedHaloBadge(86.dp)`, `3s` `WavyProgressIndicator` hold pill, and muted secondary hold action.
- **Glance AppWidget Parity (`androidx.glance`):**
  Dark `#1A1328` container (`cornerRadius(24.dp)`), `#1A1328` loading XML, `#33284A` progress track,
  `#B4B8FF` (`#C6FF66` goal-met) `LinearProgressIndicator`, and `#B4B8FF`/`#181A45` CTA pill synced with
  Room via `ActionCallback` + `updateAll(context)`.
- **Additional Details:** Deep-dive token matrices and patterns are also mirrored in
  [tokens-and-typography.md](./references/tokens-and-typography.md),
  [glass-sheets-and-components.md](./references/glass-sheets-and-components.md), and
  [motion-gestures-and-sound.md](./references/motion-gestures-and-sound.md).
- **Shortcut Slash Commands:** Invoke `/m3e` to import the entire system quickly, or target a
  single layer via `/m3e-theme` (colors, palettes, Google Fonts `tnum`), `/m3e-ui` (Bento layouts,
  `Haze` glass, opaque sheets, `120fps` components), `/m3e-audio` (`SoundPool` WAV banks + synced
  haptics), or `/m3e-audit` (checklist & gotcha scan).

---

## 10. Gotchas

- **Modal bleed-through:** Applying `Haze` or semi-transparent backgrounds to `ModalBottomSheet` causes unblurred background cards to show straight through forms. Always keep modal sheets `1.0f` opaque and blur the root screen behind them instead.
- **Silent or harsh audio:** Raw `AudioTrack` or system touch-sound audio often fails silently on phones; sub-300 Hz tones vanish on mobile speakers; unfiltered >3 kHz highs sound harsh. Always use `SoundPool` on `USAGE_MEDIA` with cached WAVs in the `360–920 Hz` sweet spot, and bump the cache folder version whenever synthesis code changes.
- **Stale profile preview:** Playing a button's default click sound before updating the active `SoundProfile` makes switching between `Droplet`, `Wood`, and `Glass` sound identical. Update state synchronously first and play the new profile's signature preview cue.
- **Broken Light Mode:** Hardcoded dark hex colors inside onboarding cards, preview tiles, or sheet containers break readability in Light Mode. Always derive card, border, and ink colors dynamically from theme tokens.
- **Cramped Bento cards:** Placing 4-option segmented pills inside narrow 2-column Bento tiles causes messy text wrapping. Place multi-segment controls inside full-width cards or opaque modal sheets.
- **Gesture hijacking:** Naive long-press handlers inside a `LazyColumn` ruin vertical scrolling. Always cancel hold progress immediately once pointer movement crosses `viewConfiguration.touchSlop`.

---

## 11. Pre-Release UI Verification Checklist

- [ ] `FontFamily.Monospace` count across source code == `0`; all metrics/timers use `tnum`.
- [ ] Unicode emojis, lorem ipsum, and dev-jargon (`Phase`, `Room`, `KSP`, `In-Memory`, `UsageStatsManager`) in UI strings == `0`.
- [ ] Cycle all 5 theme modes (`System`, `Light`, `Dusk`, `Dark`, `OLED`); verify `Light` cards, Bento gradients, theme wireframes, and switches keep high-contrast ink.
- [ ] Open every `ModalBottomSheet` in `OLED` and `Light`: confirm `100%` solid opaque surface, zero background bleed-through, `0.62f` scrim, and blurred Activity backdrop (`14.dp` on `S+`).
- [ ] Scroll cards beneath `FloatingAdaptiveDock`, FAB, `ExpressiveSnackbar`, and header utility pills across `SOLID`, `FROSTED`, and `TRANSPARENT`: confirm single `hazeSource`, specular top rim, and smooth `LITE` fallback.
- [ ] Verify clean 3-column permission rows, auto-derived time-of-day labels, non-overlapping skippable onboarding layout, quick-tap hint (`< 350ms`), scroll cancellation (`> touchSlop`), `3s` hold-to-complete / `1.5s` hold-or-Undo protection, and immediate distinct profile previews (`Droplet`, `Wood`, `Glass`).

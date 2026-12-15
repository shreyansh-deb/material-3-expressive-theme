# Haze Glass, Solid Opaque Sheets & M3E Signature Components

## 1. Window-Aware Glass vs. Solid Opaque Modal Sheets

### In-Window Floating Surfaces (`dev.chrisbanes.haze` / Web `backdrop-filter`)
Dependencies (Android): `dev.chrisbanes.haze:haze` + `dev.chrisbanes.haze:haze-materials`. On Web, pair `backdrop-filter: blur(22px)` (`FROSTED`, `rgba(..., 0.78)`) or `blur(14px)` (`TRANSPARENT`, `rgba(..., 0.52)`) with `inset 0 1px 0 rgba(255,255,255,0.22)` vertical specular rims.
- Place **strictly ONE** `Modifier.hazeSource(state = hazeState, key = "<tab>")` on the root
  scrollable container (`LazyColumn`) per tab/screen. Remove nested `hazeSource`s to prevent GPU
  overdraw.
- Apply `cadenceGlassSurface(...)` **only** to floating UI inside the same Activity window:
  1. `FloatingAdaptiveDock`
  2. Detached `+` Floating Action Button (`56.dp`, `CircleShape`)
  3. Detached `ExpressiveSnackbar` pill above the dock
  4. Top-right utility pills (Theme switcher, `?` guide button, `+ New Rule`)

| `GlassStyle` | Blur Radius | Tint Alpha | Fallback Alpha (`API < 31` / `!Haze`) | Specular Vertical Rim (`1.dp` Top -> Bottom) | Noise |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `SOLID` | None | `1.0f` | `1.0f` | Transparent | `0f` |
| `FROSTED` *(Default)* | `22.dp` | `0.78f` | `0.90f` | `White 18%` -> `White 4%` | `0.05f` |
| `TRANSPARENT` | `14.dp` | `0.52f` | `0.76f` | `White 24%` -> `White 6%` | `0.02f` |

- Animate glass tint & specular rim transitions smoothly with `tween(220, FastOutSlowInEasing)`.
- In `LITE` performance mode or `Build.VERSION.SDK_INT < Build.VERSION_CODES.S`, set
  `blurEnabled = false` inside `hazeEffect(state, style)` so scrolling remains frame-locked.

### 100% Solid Opaque Modal Bottom Sheets & Dialogs
Because Android `ModalBottomSheet` and `Dialog` render in a separate `DialogWindow`, `Haze` cannot
sample the underlying screen and would cause background text/icons to bleed through.
1. Set `containerColor = colors.sheetContainer` (`alpha = 1.0f` solid token; inner cards use
   `colors.sheetField` `alpha = 1.0f`). Never apply `hazeEffect` or translucent alpha to sheets.
2. Set `scrimColor = Color.Black.copy(alpha = 0.62f)`.
3. Track `isAnySheetOpen: Boolean` in the Activity root screen, and animate
   `animateDpAsState(if (isAnySheetOpen && SDK >= S && mode != LITE) 14.dp else 0.dp, tween(200))`
   onto `Modifier.blur(radius, BlurredEdgeTreatment.Rectangle)` wrapping the main root content
   behind the modal window.

---

## 2. Expressive Organic Shapes (`Shapes.kt`)

- Cards: `24.dp–28.dp` radius (`CadenceShapes.medium = 24.dp`, `large = 28.dp`, `extraLarge = 32.dp`).
- Pills, chips, docks, switches, FABs: `CircleShape`.
- Custom `Shape` classes using C1-continuous midpoint quadratic splines around a harmonic radius
  `r(theta) = maxR * (1 - depth + depth * cos(lobes * (theta - phase)))`:
  * `ScallopedCookieShape(lobes = 8, depthFraction = 0.095f..0.12f)` — used sparingly for active
    palette swatches, snackbar badges, Bento icon cores/halos, and active weekday day pills.
  * `FourLeafCloverShape(depthFraction = 0.145f)` — (`lobes = 4`, `phase = PI / 4`) subtle `8%`
    bottom-right card watermarks and Bento icon containers.
  * `RoundedPentagonShape(cornerRadiusRatio = 0.24f)` — Performance/accent Bento watermarks.

---

## 3. Signature Component Specs

### `TonalBentoCard` & `SurfaceBentoCard`
- `SurfaceBentoCard`: borderless `RoundedCornerShape(24.dp..26.dp)` with optional bottom-right `8%`
  clipped organic watermark (`offset(x = 30.dp, y = 30.dp)`, `size(120.dp)`).
- `TonalBentoCard`: borderless `RoundedCornerShape(28.dp)` filled with diagonal
  `Brush.linearGradient(listOf(spec.start, spec.end))`, bottom-right `144.dp` organic watermark
  (`White 8%` on dark modes, `spec.onContainer 7%` on Light mode) plus concentric `2.dp` outline
  circle watermark.

### `ScallopedHaloBadge`
Orion-style double-layered translucent halo behind the featured icon:
- Outer ring: `badgeSize + 18.dp`, `ScallopedCookieShape(8, 0.10f)`, `haloColor.copy(alpha = 0.10f)`.
- Inner ring: `badgeSize + 9.dp`, `ScallopedCookieShape(8, 0.10f)`, `haloColor.copy(alpha = 0.20f)`.
- Core badge: `badgeSize` (e.g. `44.dp–46.dp`, `86.dp` on full-screen Lockdown), `badgeColor`,
  `iconSize` (`20.dp–21.dp`, `38.dp` on Lockdown).

### `FloatingAdaptiveDock`
- Detached bottom container with `navigationBarsPadding()` + `padding(16.dp, 12.dp)` and scrollable
  screens reserving `bottom = 128.dp` content padding so items never collide with dock or FAB.
- Base height `(64f * dockScale).dp` (`dockScale` `0.85f..1.15f`), `CircleShape`, `cadenceGlassSurface`.
- Active tab uses a full `CircleShape` soft periwinkle pill (`MaterialTheme.colorScheme.primary` ->
  `#B4B8FF` dark / `primaryContainer` light) and deep indigo ink (`onPrimary` -> `#181A45`),
  except `SHAPE_SHIFT` which renders a soft organic scalloped icon indicator.
- Supports 4 styles: `PILL` (expands active tab label horizontally), `ICONS_ONLY`, `LABELED`,
  `SHAPE_SHIFT`.

### `ExpressiveSnackbar`
- Detached `CircleShape` pill in `SnackbarIndigo` (`#474ED1`), respecting `GlassStyle` tint alpha,
  entering with `slideInVertically + fadeIn + scaleIn(0.94f)` using snappy spring physics.
- Left `38.dp` `ScallopedCookieShape` `#DCE0FF` badge + `#22277A` icon, crisp white `bodyMedium`,
  optional dark translucent `#52090B2E` `CircleShape` action pill (`Undo`), and `X` dismiss button.

### `ExpressiveSwitch`
- `54.dp x 32.dp` `CircleShape` pill track with `1.5.dp` subtle outline only when OFF.
- Spring-animated thumb grows from `18.dp` (`offset 7.dp`, displaying `Icons.Rounded.Close`) to
  `24.dp` (`offset 26.dp`, displaying `Icons.Rounded.Check`) via `Crossfade` + `tactilePressScale`.

### `WavyProgressIndicator`
- Leaf `Canvas` drawing an animated sine wave for active progress followed by a `strokeWidth * 1.4f`
  gap, flat rounded track (`0.42f` endpoint dot), and bold active end-cap dot (`strokeWidth * 0.85f`),
  paired with `tabularMetricStyle` percentage readout (`WavyPercentageReadout`).
- Isolate infinite phase (`1750ms` normal / `2600ms` `LITE`) inside `WavyTrackCanvas` using a
  `remember { Path() }` reused every frame (`stepPx = 2f`, `4f` in `LITE`) so parent cards never
  recompose.
- Provide BOTH a `progress: Float?` (spring-animated + indeterminate) variant and a direct
  `progressState: State<Float>` variant (zero spring lag for real-time hold gestures).

### Settings & Personalization UX (`SettingsScreen` + `AppearanceSheet`)
- **2x3 Quick Toggles Pill Grid** at top -> full-width tonal Bento hero **Look & Feel** card with
  3-dot live palette preview -> full-width **Sound & Haptics** card (single-row profile pill +
  4 interactive preview pills + volume slider) -> **Performance & Motion** Bento card -> clean
  grouped card for Permissions & Replay Tutorial (never expose internal `Developer Tools`). Keep
  segmented controls on a single clean row—never wrap onto 2 lines.
- **`AppearanceSheet`** (100% solid opaque): miniature wireframe UI cards for all 5 theme modes
  (each dynamically shaded with that mode's exact canvas/card/pill/primary tokens), 8-lobe
  `ScallopedCookieShape` swatch selectors, Dynamic Color switch (API 31+), live font preview pills,
  3-way Glass selector, Dock Style mini-mockups, and Dock Size / Text Size sliders with step ticks.
- **Synchronous Sound Profile Selector:** Tapping `Droplet`, `Wood`, or `Glass` inside Settings must
  update the active profile synchronously inside the sound engine FIRST and immediately play that
  selected profile's signature cue (never fire the generic stale tap sound).

### Intentional Low-Clutter Screen & Form Patterns
- **Auto-Derive Obvious Inputs:** Infer derived buckets automatically from primary inputs (e.g.,
  derive `Morning` / `Afternoon` / `Evening` / `Night` dynamically from a selected reminder time via a
  live non-interactive pill readout) instead of cluttering forms with duplicate manual period chips.
- **Clean 3-Column Permission Rows:** `[40.dp tinted Rounded-icon circle]` → `[Modifier.weight(1f) title + concise plain-English why-needed sentence]` → `[fixed-width single-line Grant / Granted pill]`. Never wrap secondary tag chips beside permission titles.
- **Skippable Onboarding Viewport Layout:** Keep an always-visible `Skip` pill anchored in the
  top-right corner on every page, wrap scrollable page content in `Modifier.weight(1f)`, and keep
  page indicators + bottom CTAs inside a separate `navigationBarsPadding()` footer column so buttons
  never overlap body cards on smaller displays.

---

## 4. Launcher Icon, Splash Screen & Glance Widget Alignment

- **Adaptive Launcher Icon (`mipmap-anydpi-v26`):** `108dp` layered vector icon pairing a deep
  pitch-black `#0D0E1A -> #1E2154` gradient background (`ic_launcher_background.xml`) with a centered
  `66dp`-safe-zone periwinkle `#B4B8FF` 8-lobe scalloped emblem + `#181A45` geometric core motif
  (`ic_launcher_foreground.xml`), plus single-channel white `#FFFFFF` `evenOdd` silhouette
  (`ic_launcher_monochrome.xml`) for Android 13+ Material You themed icons.
- **Zero-Flash Pitch-Black Splash Screen (`androidx.core:core-splashscreen`):**
  `Theme.SplashScreen` (`windowSplashScreenBackground = #000000`, `windowSplashScreenAnimatedIcon`,
  `windowSplashScreenIconBackgroundColor = #0D0E1A`, `postSplashScreenTheme = Theme.Cadence`).
  Call `installSplashScreen().setKeepOnScreenCondition { !isPrefsReady }` before `super.onCreate()`
  so launch transitions smoothly without white flashes or blank pre-DataStore frames.
- **Full-Screen Overlays & Glance Widgets:** Pitch-black `#000000` + tone-matched radial glow for
  focused takeovers (`Lockdown`, `Focus Shield`) with high-friction `3s` wavy hold pills; deep-plum
  `#1A1328` `cornerRadius(24.dp)` + `#B4B8FF`/`#181A45` CTA pill + `#C6FF66` goal-met bar for
  Home Screen Glance widgets.

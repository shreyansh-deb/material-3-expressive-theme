# Tokens, Theme Morphing & Curated Typography

## 1. Surface Tokens Across 5 Theme Modes

Provide both `MaterialTheme.colorScheme` and an extended `@Immutable` `CompositionLocal` holding
these tokens (`OLED` is default).

| Token | `LIGHT` | `DUSK` | `DARK` | `OLED` *(Default)* |
| :--- | :--- | :--- | :--- | :--- |
| `canvas` | `#F8F8FC` | `#191926` | `#121216` | `#000000` |
| `card` | `#ECECF4` | `#242436` | `#1E1E26` | `#14141C` |
| `elevated` | `#FFFFFF` | `#2E2E44` | `#282834` | `#1C1C26` |
| `nestedPill` | `#E0E2F0` | `#34344D` | `#2D2D3C` | `#1E1E28` |
| `sheetContainer` | `#F2F2F8` | `#242436` | `#1E1E26` | `#16161F` |
| `sheetField` | `#E4E4EE` | `#303046` | `#282834` | `#20202C` |
| `onCanvas` / `onSurface` | `#141526` | `#EFEFFE` | `#F2F2FA` | `#F5F5FD` |
| `onSurfaceVariant` | `#4D5170` | `#B0B3D1` | `#A8AAC2` | `#A6A8C0` |
| `hairline` *(unused on cards)* | `#0D181A45` | `#14B4B8FF` | `#0FFFFFFF` | `#0AFFFFFF` |

- `SYSTEM` resolves to `DARK` when `isSystemInDarkTheme()` is true, else `LIGHT`.
- **Android Dynamic Color (API 31+):** When enabled, start from
  `dynamicDarkColorScheme(context)` / `dynamicLightColorScheme(context)` and override surface and
  background tokens (`background`, `surface`, `surfaceVariant`, `surfaceContainerLowest..Highest`,
  `onBackground`, `onSurface`, `onSurfaceVariant`, `outline`, `outlineVariant`) with the active
  theme mode's `SurfaceBundle` so OLED true-black `#000000` or Dusk `#191926` contrast is never
  overwritten by muddy wallpaper greys.

---

## 2. Accent Palettes & Semantic Accents

### Curated Accent Palettes (`ORION` Default)

| Palette | Dark Primary | Dark OnPrimary | Dark Container | Light Primary | Light Container | Promo |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ORION` | `#B4B8FF` | `#181A45` | `#4347C7` | `#4347C7` | `#DDE0FF` | `#5E1B75` |
| `OCEAN` | `#7CC6FE` | `#0B2239` | `#1A365D` | `#145FA0` | `#D6ECFF` | `#1E3A7A` |
| `FOREST` | `#78D696` | `#0B2616` | `#183D2B` | `#1D7442` | `#D6F5E1` | `#1A5C52` |
| `SUNSET` | `#F4A582` | `#33150C` | `#4A2525` | `#B84E2C` | `#FFE2D6` | `#5C4317` |
| `ROSE` | `#F7B8CC` | `#360E1D` | `#4A1C2E` | `#B03462` | `#FFDFEA` | `#6B1F35` |

### Semantic Accents
* **Lime:** `#C6FF66` (`onLime` `#141A08`)
* **Emerald:** `#246D48` (`onEmerald` `#D6FFE8`)
* **Coral:** `#FF5C77` (`onCoral` `#2B0710`)
* **Snackbar Royal Indigo:** `#474ED1` (white `#FFFFFF` text, `#DCE0FF` scalloped badge,
  `#22277A` icon tint, `#52090B2E` action pill)

---

## 3. Tonal Bento Surface Palette (Dark Gradients + Light Pastels)

Use borderless diagonal gradient cards (`Brush.linearGradient(listOf(spec.start, spec.end))`) for
hero cards, Settings Bento tiles, and intro explainers, plus `spec.start` / `spec.pillContainer` for
icon halos.

### Dark Modes (`OLED`, `DARK`, `DUSK`)

| Tone | `start` | `end` | `onContainer` | `subtleText` | `pillContainer` | `onPill` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ROYAL_BLUE` | `#1E3A7A` | `#162C5E` | `#FFFFFF` | `#C8D8FF` | `#B4B8FF` | `#181A45` |
| `PLUM` | `#5E1B75` | `#48145C` | `#FFFFFF` | `#EBCBF7` | `#B4B8FF` | `#181A45` |
| `TEAL` | `#1A5C52` | `#12443D` | `#FFFFFF` | `#BCEEE5` | `#78D696` | `#0B2616` |
| `BRONZE` | `#5C4317` | `#45310E` | `#FFFFFF` | `#F6DEB0` | `#C6FF66` | `#141A08` |
| `ROSE` | `#6B1F35` | `#501526` | `#FFFFFF` | `#FFD1DF` | `#F7B8CC` | `#360E1D` |

### Light Mode (`LIGHT`)

| Tone | `start` | `end` | `onContainer` | `subtleText` | `pillContainer` | `onPill` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ROYAL_BLUE` | `#DDE2FF` | `#CFD6FF` | `#141B4D` | `#374285` | `#4347C7` | `#FFFFFF` |
| `PLUM` | `#F0DCFA` | `#E5C8F5` | `#360E47` | `#613178` | `#5E1B75` | `#FFFFFF` |
| `TEAL` | `#D0EFE8` | `#BFE6DD` | `#0B2E29` | `#235950` | `#1A5C52` | `#FFFFFF` |
| `BRONZE` | `#F8E7CA` | `#F1DAB2` | `#382609` | `#6B4C19` | `#5C4317` | `#FFFFFF` |
| `ROSE` | `#FADBE5` | `#F4C8D6` | `#420E20` | `#752942` | `#6B1F35` | `#FFFFFF` |

---

## 4. Fluid `220ms` Theme & Palette Morphing

Animate both `ColorScheme` tokens and extended Bento surface/tonal colors with `tween(220, FastOutSlowInEasing)`
when `!disableAnimations && performanceMode != LITE` (bypass with `rememberUpdatedState` in `LITE`):

```kotlin
private val ThemeMorphSpec = tween<Color>(
    durationMillis = 220,
    easing = FastOutSlowInEasing,
)

// Sync system bars cleanly via SideEffect (no Activity recreation):
val insetsController = WindowCompat.getInsetsController(window, view)
insetsController.isAppearanceLightStatusBars = !isDark
insetsController.isAppearanceLightNavigationBars = !isDark
```

Animate: `primary`, `onPrimary`, `primaryContainer`, `onPrimaryContainer`, `secondary`,
`onSecondary`, `secondaryContainer`, `onSecondaryContainer`, `tertiary`, `onTertiary`,
`background`, `onBackground`, `surface`, `onSurface`, `surfaceVariant`, `onSurfaceVariant`,
`surfaceContainerLowest`..`Highest`, `outline`, `outlineVariant`, plus all `TonalBentoSpec` and
extended surface colors.

---

## 5. Curated Google Fonts Typography & `tnum` Rules

### Dependencies & Certs
- Add `androidx.compose.ui:ui-text-google-fonts`.
- Configure `GoogleFont.Provider` (`"com.google.android.gms.fonts"`, `"com.google.android.gms"`,
  `R.array.com_google_android_gms_fonts_certs` in `res/values/font_certs.xml`) AND bundle local
  `res/font/*.ttf` weights (`Normal`, `Medium`, `SemiBold`, `Bold`) inside the same `FontFamily(...)`
  as instant offline fallbacks before Google Fonts finishes downloading.

### Switchable Font Families
1. `PLUS_JAKARTA` *(Default)*: **Plus Jakarta Sans** — warm geometric sans with clean sculpted numerals.
2. `OUTFIT`: **Outfit** — soft rounded modern Material 3 feel.
3. `SPACE_GROTESK`: **Space Grotesk** — crisp tech-editorial feel.
4. `SYSTEM`: `FontFamily.SansSerif`.

### Scale & Tabular Numerals
- Scale all `TextUnit` styles smoothly across `0.85f..1.20f` (`fontScale.coerceIn(0.85f, 1.20f)`).
- Editorial type hierarchy: `displayLarge` `40.sp`/`-0.5.sp`, `displaySmall` `31.sp`/`-0.45.sp`,
  `headlineLarge` `27.sp`/`-0.4.sp`, `headlineMedium` `22.sp`/`-0.3.sp`, `headlineSmall` `19.sp`/`-0.2.sp`,
  `titleLarge` `18.sp`/`-0.2.sp`, `titleMedium` `15.5.sp`/`-0.1.sp`, `titleSmall` `13.5.sp`,
  `bodyLarge` `15.sp`, `bodyMedium` `13.5.sp`, `bodySmall` `12.sp`, `labelLarge` `14.sp`,
  `labelMedium` `12.5.sp`, `labelSmall` `11.sp`.
- **Ban `FontFamily.Monospace` everywhere.** Use the active font family with `fontFeatureSettings = "tnum"`:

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

## 6. Web / HTML Token Parity

When applying this system to Web/HTML interfaces:
- Map the 5 theme modes (`oled`, `dark`, `dusk`, `light`, `system` via `prefers-color-scheme`) to CSS custom properties (`--canvas`, `--card`, `--elevated`, `--nested-pill`, `--sheet-container`, `--sheet-field`, `--text`, `--text-muted`, `--primary`, `--on-primary`) transitioning smoothly with `transition: background-color 220ms cubic-bezier(0.4, 0, 0.2, 1), color 220ms cubic-bezier(0.4, 0, 0.2, 1)` (respecting `prefers-reduced-motion`).
- Load `Plus Jakarta Sans`, `Outfit`, and `Space Grotesk` via Google Fonts and apply `font-variant-numeric: tabular-nums; font-feature-settings: "tnum";` to all metrics, badges, timers, and readouts (never `monospace`).
- Never draw stiff `1px solid` grey borders on Bento cards; rely on tonal canvas-to-card contrast and diagonal linear-gradient Bento tiles.

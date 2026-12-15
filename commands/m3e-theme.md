---
description: "Scaffold, implement, or upgrade the Material 3 Expressive 5-mode animated theme engine (OLED, Dark, Dusk, Light, System), 5 tonal Bento palettes, Dynamic Material You override, Plus Jakarta Sans tabular typography (tnum), and Web CSS custom properties. Trigger via /m3e-theme or when setting up colors, fonts, or theme switching."
---

# /m3e-theme — 5-Mode Animated Theme Engine & Typography

Apply this workflow to whatever Android Jetpack Compose or Web codebase, module, or theme layer the user specifies. If `material-3-expressive-theme` is installed alongside this skill, read [tokens-and-typography.md](skills/material-3-expressive-theme/references/tokens-and-typography.md) for full matrices; all critical rules are summarized below.

## Steps

1. **Implement 5 Switchable Theme Modes (`OLED` Default):**
   - `OLED`: canvas `#000000`, card `#14141C`, elevated `#1C1C26`, nestedPill `#1E1E28`, sheetContainer `#16161F`, sheetField `#20202C`, hairline `#0AFFFFFF` *(only where needed)*.
   - `DARK`: canvas `#121216`, card `#1E1E26`, elevated `#282834`, nestedPill `#2D2D3C`, sheetContainer `#1E1E26`, sheetField `#282834`.
   - `DUSK`: canvas `#191926`, card `#242436`, elevated `#2E2E44`, nestedPill `#34344D`, sheetContainer `#242436`, sheetField `#303046`.
   - `LIGHT`: canvas `#F8F8FC`, card `#ECECF4`, elevated `#FFFFFF`, nestedPill `#E0E2F0`, sheetContainer `#F2F2F8`, sheetField `#E4E4EE`, primary `#4347C7`, onPrimary `#FFFFFF`, onCanvas `#141526`.
   - `SYSTEM`: follows `isSystemInDarkTheme()` / `prefers-color-scheme`.

2. **Wire 5 Curated Accent Palettes + Tonal Bento Gradients:**
   - Palettes: `ORION` (`#B4B8FF` / `#4347C7` / `#5E1B75`), `OCEAN` (`#7CC6FE`), `FOREST` (`#78D696`), `SUNSET` (`#F4A582`), `ROSE` (`#F7B8CC`).
   - Semantic accents: Lime `#C6FF66` (`#141A08`), Emerald `#246D48` (`#D6FFE8`), Coral `#FF5C77`.
   - When Dynamic Material You (`API 31+`) is ON, apply `dynamicDarkColorScheme` / `dynamicLightColorScheme` and **override surface/background tokens** from the active mode bundle so `OLED` remains `#000000` and `DUSK` remains `#191926`.
   - Define `TonalBentoSpec` diagonal gradient fills (`ROYAL_BLUE`, `PLUM`, `TEAL`, `BRONZE`, `ROSE`) with high-contrast pastel equivalents for Light Mode. Zero hardcoded dark hex inks on cards or tiles.

3. **Animate Transitions (`220ms` Morphing):**
   - Animate every `ColorScheme`, Bento fill, and glass tint with `animateColorAsState(..., tween(220, FastOutSlowInEasing))` (bypassed in `LITE` mode or when `disableAnimations` is true).
   - Sync `WindowCompat.getInsetsController(window, view).isAppearanceLightStatusBars / isAppearanceLightNavigationBars` cleanly via `SideEffect` (never recreate Activity).

4. **Configure Google Fonts + Local Fallback + `tnum` Numerals:**
   - Support 4 families: `Plus Jakarta Sans` (default), `Outfit`, `Space Grotesk`, `System` (`androidx.compose.ui:ui-text-google-fonts` + GMS certs `font_certs.xml` + bundled `res/font/*.ttf`).
   - Scale fonts cleanly across `0.85f..1.20f`.
   - Ban `FontFamily.Monospace` everywhere; apply `fontFeatureSettings = "tnum"` (`font-variant-numeric: tabular-nums` on Web) with `FontWeight.SemiBold` strictly on counters, percentages, timers, and slider readouts.

5. **Web / HTML Parity (If Applicable):**
   - Expose 5-mode CSS custom properties with `220ms cubic-bezier(0.4, 0, 0.2, 1)` transitions and sentence-case UI typography.

6. **Verify:** Confirm all 5 themes switch with crisp ink contrast (especially `Light` mode), zero Activity flicker, and zero `FontFamily.Monospace` occurrences.

## Target Scope

Apply to: $ARGUMENTS

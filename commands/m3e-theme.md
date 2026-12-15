---
description: "Scaffold or update the Material 3 Expressive 5-mode animated theme engine (OLED, Dark, Dusk, Light, System), 5 Bento palettes, Material You override, Plus Jakarta Sans tnum typography, and Web CSS tokens. Trigger via /m3e-theme."
---

# /m3e-theme — Theme Engine, Palettes & Typography

Read [tokens-and-typography.md](skills/material-3-expressive-theme/references/tokens-and-typography.md) (and [font_certs.xml](skills/material-3-expressive-theme/resources/font_certs.xml)) when available, then apply:

1. **5 Theme Modes (`OLED` Default):** `OLED` (`#000000` / `#14141C` / `#16161F`), `DARK` (`#121216` / `#1E1E26`), `DUSK` (`#191926` / `#242436` / `#2E2E44`), `LIGHT` (`#F8F8FC` / `#ECECF4` / `#141526` ink / `#4347C7` primary), and `SYSTEM`. Ensure full Light Mode contrast with zero hardcoded dark colors.
2. **5 Palettes + Dynamic Color (`API 31+`):** `ORION` (`#B4B8FF`), `OCEAN` (`#7CC6FE`), `FOREST` (`#78D696`), `SUNSET` (`#F4A582`), `ROSE` (`#F7B8CC`) + diagonal tonal Bento pairs (`ROYAL_BLUE`, `PLUM`, `TEAL`, `BRONZE`, `ROSE`) and semantic `Lime` `#C6FF66`, `Emerald` `#246D48`, `Coral` `#FF5C77`. Override Material You surfaces with the mode's exact canvas/card tokens.
3. **`220ms` Morphing & System Bars:** Animate `ColorScheme`, Bento fills, and glass tints via `tween(220, FastOutSlowInEasing)` (`LITE` disables morphing). Sync `isAppearanceLightStatusBars / NavigationBars` via `SideEffect`.
4. **Google Fonts + `tnum`:** Configure `Plus Jakarta Sans` (default), `Outfit`, `Space Grotesk`, `System` (`ui-text-google-fonts` + `res/font/*.ttf` fallback, `0.85x–1.20x` scaling). Ban `FontFamily.Monospace`; apply `fontFeatureSettings = "tnum"` on numeric readouts. Map `--canvas`/`--card` CSS variables for Web parity.

## Target Scope

Apply to: $ARGUMENTS

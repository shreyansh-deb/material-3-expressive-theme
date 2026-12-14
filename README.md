# Orion M3E Compose UI

An **Antigravity Skill & Plugin** for designing and building **Orion-Store-inspired Material 3 Expressive (M3E) Jetpack Compose UIs** on Android.

## What's Inside

- **5-Mode Animated Theme Engine:** `OLED` (default), `Dark`, `Dusk`, `Light`, and `System` with smooth `220ms` color-scheme morphing and synced system bar contrast.
- **5 Tonal Bento Palettes + Dynamic Color:** `Orion`, `Ocean`, `Forest`, `Sunset`, and `Rose`, plus Android 12+ Material You support.
- **Editorial Google Fonts Typography:** `Plus Jakarta Sans` (default), `Outfit`, `Space Grotesk`, and `System`, using `fontFeatureSettings = "tnum"` tabular numerals instead of robotic monospace.
- **Real-Time Haze Glass + Solid Opaque Sheets:** `Solid`, `Frosted`, and `Transparent` glass modes with specular rims for in-window floating surfaces (`FloatingAdaptiveDock`, FAB, snackbar), paired with 100% opaque `ModalBottomSheet` surfaces and blurred underlying root content.
- **Organic M3E Shapes & Bento Surfaces:** `ScallopedCookieShape` (8-lobe), `FourLeafCloverShape`, `RoundedPentagonShape`, concentric halos, and corner watermarks.
- **120fps Motion, Gestures & Procedural Sound:** Peak display refresh rate selection, `graphicsLayer` animations, scroll-safe 3-second hold-to-complete gestures, and warm low-pass-filtered `SoundPool` + `VibrationEffect` haptics.

## Repository Contents

- `plugin.json` — Antigravity plugin manifest
- `skills/orion-m3e-compose-ui/SKILL.md` — Core skill instructions and implementation rules
- `skills/orion-m3e-compose-ui/references/tokens-and-typography.md` — Color tokens, palettes, shapes, and Google Fonts typography setup
- `skills/orion-m3e-compose-ui/references/glass-sheets-and-components.md` — Haze glass architecture, opaque sheets, dock, snackbar, switch, wavy progress, icons, widget
- `skills/orion-m3e-compose-ui/references/motion-gestures-and-sound.md` — 120fps performance, hold gestures, and procedural `SoundPool` synthesis
- `skills/orion-m3e-compose-ui/resources/font_certs.xml` — Google Fonts GMS certificates for `res/values/`

## Install & Share

### Option 1: Install as an Antigravity Plugin (CLI)

```bash
agy plugin install https://github.com/shreyansh-deb/orion-m3e-compose-ui
```

### Option 2: Install as a Standalone Skill

Copy `skills/orion-m3e-compose-ui/` into your Antigravity skills folder:

- **Global (Antigravity Desktop / CLI):** `~/.gemini/config/skills/orion-m3e-compose-ui/`
- **Global (Antigravity Android):** `/data/user/0/com.agy/files/.gemini/config/skills/orion-m3e-compose-ui/`
- **Per-Project Workspace:** `<your-android-project>/.agents/skills/orion-m3e-compose-ui/`

## Usage

Once installed, start a new conversation (or call `/orion-m3e-compose-ui`) and ask Antigravity to design, theme, build, or audit your Android Jetpack Compose UI using the Orion M3E system.

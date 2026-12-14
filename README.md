<p align="center">
  <img src="assets/hero-banner.png" alt="Material 3 Expressive Theme Hero Banner" width="100%" />
</p>

<h1 align="center">Material 3 Expressive Theme</h1>

<p align="center">
  <strong>A flagship Material 3 Expressive (M3E) design system &amp; engineering specification for Kotlin + Jetpack Compose.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Kotlin-2.0%2B-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin 2.0+" />
  <img src="https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose Material 3" />
  <img src="https://img.shields.io/badge/Android-API%2026%E2%80%9335-3DDC84?style=for-the-badge&logo=android&logoColor=0B2616" alt="Android API 26-35" />
  <img src="https://img.shields.io/badge/Antigravity-Skill%20%26%20Plugin-B4B8FF?style=for-the-badge" alt="Antigravity Skill & Plugin" />
  <img src="https://img.shields.io/badge/License-MIT-246D48?style=for-the-badge" alt="MIT License" />
</p>

---

**Material 3 Expressive Theme** packages a complete, battle-tested Android UI architecture into an AI-ready **Antigravity Skill & Plugin** as well as a clean standalone reference guide. Instead of generic grey wireframe cards, silent taps, or bleeding modal sheets, it gives any Jetpack Compose app borderless tonal Bento surfaces, live `Haze` backdrop blur, zero-bleed opaque bottom sheets, editorial Google Fonts with tabular numerals (`tnum`), 120fps render-layer animations, and procedural `SoundPool` tactile feedback.

---

## Live Android Reference Gallery

Real screenshots captured directly from a Jetpack Compose implementation across **OLED**, **Dusk**, and **Light** modes:

<p align="center">
  <img src="assets/live-app-showcase.png" alt="Live Android Reference Gallery across Dusk, Light, OLED and Look & Feel Sheet" width="100%" />
</p>

---

## Architecture & Visual Design System

### 1. 5-Mode Animated Theme Engine, Tonal Bento & Organic Shapes

- **5 Theme Modes (`OLED` default, `Dark`, `Dusk`, `Light`, `System`)** with smooth `220ms` `FastOutSlowInEasing` color morphing and synced status/navigation bar ink without Activity recreation.
- **5 Curated Tonal Palettes (`Orion`, `Ocean`, `Forest`, `Sunset`, `Rose`) + Material You Dynamic Color (API 31+)** that preserves true OLED `#000000` and Dusk `#191926` canvas tokens.
- **Borderless Tonal Bento Surfaces** paired with `8%` corner-bleeding organic watermarks and C1-continuous shapes (`ScallopedCookieShape`, `FourLeafCloverShape`, `RoundedPentagonShape`).

<p align="center">
  <img src="assets/themes-and-palettes.png" alt="5 Theme Modes, Tonal Bento Surfaces, Accent Palettes, and Organic M3E Shapes" width="100%" />
</p>

---

### 2. Window-Aware Haze Glass & Zero-Bleed Opaque Modal Sheets

Android `ModalBottomSheet` runs in a separate `DialogWindow`, meaning `Haze` backdrop blur cannot sample behind it and translucent sheet tints bleed background cards into form fields. This architecture solves both cleanly:

- **In-Window Floating UI (`dev.chrisbanes.haze`):** Strictly **one** `Modifier.hazeSource` per scrollable `LazyColumn` feeds `Solid`, `Frosted` (`22.dp` blur, `0.78f` tint, `18% -> 4%` specular rim), and `Transparent` (`14.dp` blur, `0.52f` tint) glass on the floating pill dock, detached `+` FAB, snackbar, and header pills.
- **100% Solid Opaque Modal Sheets:** Every `ModalBottomSheet` uses solid `1.0f` surface tokens (`#16161F` OLED / `#F2F2F8` Light) + `62%` black scrim, while animating `Modifier.blur(14.dp)` onto the underlying root screen container on Android 12+.

<p align="center">
  <img src="assets/glass-and-sheets.png" alt="Real-Time Haze Glass Modes and Zero Bleed-Through Opaque Modal Sheet Architecture" width="100%" />
</p>

---

### 3. Editorial Typography (`tnum`), 120fps Motion & Procedural SoundPool

- **Zero Monospace Overuse:** Curated Google Fonts (**Plus Jakarta Sans**, **Outfit**, **Space Grotesk**, **System**) with `fontFeatureSettings = "tnum"` on numeric metrics, sliders, and progress readouts (`0.85x – 1.20x` scaling) plus bundled `res/font/*.ttf` offline fallbacks.
- **120fps Render-Layer Discipline:** Peak `preferredDisplayModeId` refresh rate selection, stable `LazyColumn` keys/contentTypes/`animateItem`, `graphicsLayer` press-scale, leaf-isolated `WavyProgressIndicator` sine canvas, and scroll-safe `3,000ms` press-and-hold gestures.
- **Zero-Asset Procedural Audio (`SoundPool` + `VibrationEffect`):** Synthesizes 44.1 kHz mono `.wav` effects filtered through a `2,200 Hz` 2-pole Butterworth low-pass (`playSoftTap`, `playToggle`, `playTabSelect`, `playHydrationDroplet`, `playHabitComplete`, `playDetentTick`, `playUndoOrDelete`) across `Droplet`, `Wood`, and `Glass` sound profiles.

<p align="center">
  <img src="assets/typography-motion-audio.png" alt="Google Fonts Typography with Tabular Numerals, 120fps Motion, and SoundPool Synthesis" width="100%" />
</p>

---

## Core Specs at a Glance

| Pillar | What's Specified | Key Files |
| :--- | :--- | :--- |
| **Color & Themes** | 5 theme modes, 5 tonal Bento gradients, Light pastel inversion, `220ms` color morphing | [`tokens-and-typography.md`](skills/material-3-expressive-theme/references/tokens-and-typography.md) |
| **Typography** | Google Fonts (`Plus Jakarta Sans`, `Outfit`, `Space Grotesk`), GMS certs, `tnum` helper | [`font_certs.xml`](skills/material-3-expressive-theme/resources/font_certs.xml) |
| **Glass & Sheets** | `Haze` `Solid`/`Frosted`/`Transparent`, specular rims, `1.0f` opaque sheets + root blur | [`glass-sheets-and-components.md`](skills/material-3-expressive-theme/references/glass-sheets-and-components.md) |
| **Components** | `FloatingAdaptiveDock`, `ExpressiveSnackbar`, `ExpressiveSwitch`, `WavyProgressIndicator`, Glance widget, adaptive icon & splash | [`glass-sheets-and-components.md`](skills/material-3-expressive-theme/references/glass-sheets-and-components.md) |
| **Motion & Audio** | Peak Hz, `graphicsLayer` scale, scroll-safe 3s holds, Butterworth `SoundPool` + haptics | [`motion-gestures-and-sound.md`](skills/material-3-expressive-theme/references/motion-gestures-and-sound.md) |

---

## Repository Structure

```text
material-3-expressive-theme/
├── plugin.json                                     # Antigravity plugin manifest
├── README.md
├── LICENSE
├── assets/                                         # Showcase diagrams & reference gallery
│   ├── hero-banner.png
│   ├── live-app-showcase.png
│   ├── themes-and-palettes.png
│   ├── glass-and-sheets.png
│   └── typography-motion-audio.png
└── skills/
    └── material-3-expressive-theme/
        ├── SKILL.md                                # Primary skill rules & implementation checklist
        ├── references/
        │   ├── tokens-and-typography.md
        │   ├── glass-sheets-and-components.md
        │   └── motion-gestures-and-sound.md
        └── resources/
            └── font_certs.xml
```

---

## Install & Use With Antigravity

### Option 1 — Install as an Antigravity Plugin (Desktop / CLI)

```bash
agy plugin install https://github.com/shreyansh-deb/material-3-expressive-theme
```

### Option 2 — Install as a Skill (Desktop, Android, or Per-Project)

Clone this repository or download the `skills/material-3-expressive-theme/` folder into your Antigravity skills path:

- **Antigravity Desktop / CLI (Global):** `~/.gemini/config/skills/material-3-expressive-theme/`
- **Antigravity Android (Global):** `/data/user/0/com.agy/files/.gemini/config/skills/material-3-expressive-theme/`
- **Single Android Project Workspace:** `<your-project>/.agents/skills/material-3-expressive-theme/`

### Triggering in Chat

Start a new conversation (or invoke `/material-3-expressive-theme`) and prompt Antigravity naturally, for example:
- *"Design our Android Jetpack Compose theme engine and Bento settings hub using Material 3 Expressive Theme."*
- *"Audit our Compose modal sheets, font numerals, and floating dock blur against Material 3 Expressive Theme."*

---

## License

MIT — see [`LICENSE`](LICENSE).

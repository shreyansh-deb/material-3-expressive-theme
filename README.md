<p align="center">
  <img src="assets/hero-banner.png" alt="Material 3 Expressive Theme Hero Banner" width="100%" />
</p>

<h1 align="center">Material 3 Expressive Theme</h1>

<p align="center">
  <strong>A flagship Material 3 Expressive (M3E) design system, Agent Skills suite &amp; slash commands for Android (Jetpack Compose) and Web UIs.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Kotlin-2.0%2B-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin 2.0+" />
  <img src="https://img.shields.io/badge/Jetpack%20Compose%20%26%20Web-Material%203-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose and Web Material 3" />
  <img src="https://img.shields.io/badge/Agents-Antigravity%20%7C%20Claude%20%7C%20Codex%20%7C%20Gemini%20%7C%20Cursor-B4B8FF?style=for-the-badge" alt="Multi-Agent Ready" />
  <img src="https://img.shields.io/badge/Android-API%2026%E2%80%9335-3DDC84?style=for-the-badge&logo=android&logoColor=0B2616" alt="Android API 26-35" />
  <img src="https://img.shields.io/badge/License-MIT-246D48?style=for-the-badge" alt="MIT License" />
</p>

---

**Material 3 Expressive Theme** builds interfaces that feel warm, physical, calm, and responsive at 120fps across both **Android (Jetpack Compose)** and **Web/HTML**, eliminating sterile flat wireframes and generic UI templates. It pairs borderless tonal Bento cards with live backdrop-blur glass, zero-bleed opaque sheets, `Plus Jakarta Sans` tabular (`tnum`) typography, low-friction UX rules, and 3 acoustically distinct procedural `SoundPool` audio banks synced with haptics—packaged with **5 Agent Skills & Slash Commands** ready for every major AI coding agent.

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

- **In-Window Floating UI (`dev.chrisbanes.haze` / CSS `backdrop-filter`):** Strictly **one** `Modifier.hazeSource` per scrollable `LazyColumn` feeds `Solid`, `Frosted` (`22.dp` blur, `0.78f` tint, `18% -> 4%` specular rim), and `Transparent` (`14.dp` blur, `0.52f` tint) glass on the floating pill dock, detached `+` FAB, snackbar, and header pills.
- **100% Solid Opaque Modal Sheets:** Every `ModalBottomSheet` uses solid `1.0f` surface tokens (`#16161F` OLED / `#F2F2F8` Light) + `62%` black scrim, while animating `Modifier.blur(14.dp)` onto the underlying root screen container on Android 12+.

<p align="center">
  <img src="assets/glass-and-sheets.png" alt="Real-Time Haze Glass Modes and Zero Bleed-Through Opaque Modal Sheet Architecture" width="100%" />
</p>

---

### 3. Editorial Typography (`tnum`), 120fps Motion & 3 Procedural Sound Banks

- **Zero Monospace Overuse:** Curated Google Fonts (**Plus Jakarta Sans**, **Outfit**, **Space Grotesk**, **System**) with `fontFeatureSettings = "tnum"` on numeric metrics, sliders, and progress readouts (`0.85x – 1.20x` scaling) plus bundled `res/font/*.ttf` offline fallbacks. Zero Unicode emojis anywhere.
- **120fps Render-Layer Motion & Low-Friction UX:** Peak `preferredDisplayModeId` refresh rate selection, stable `LazyColumn` keys/contentTypes/`animateItem`, `graphicsLayer` press-scale, scroll-safe `3,000ms` hold gestures (`touchSlop` cancellation), clean 3-column Permission Rows, auto-derived contextual inputs (like Morning/Afternoon/Evening/Night buckets from time), and skippable `navigationBarsPadding()` onboarding layouts.
- **3 Acoustically Distinct WAV Banks (`SoundPool` on `USAGE_MEDIA` + Synced `VibrationEffect`):**
  - **`Droplet`** (`2,200 Hz` LPF): Organic water pitch glides (`380 -> 880 Hz` bubble resonance, `340 -> 560 Hz` / `520 -> 310 Hz` toggles).
  - **`Wood`** (`1,800 Hz` LPF): Hollow bamboo/marimba percussion combining a `4ms` band-passed noise mallet (`900–1,400 Hz`), damped sine, and `2.76x` overtone with dry `35–65ms` decay.
  - **`Glass`** (`2,900 Hz` LPF): Frosted crystal shimmer layering `1.0x + 2.42x + 3.85x` harmonics with delicate `3ms` attack and airy `110–220ms` decay.
  - **Synchronous Profile Preview Rule:** Switching sound profiles updates state synchronously first and plays the newly chosen profile's signature preview cue right away.

<p align="center">
  <img src="assets/typography-motion-audio.png" alt="Google Fonts Typography with Tabular Numerals, 120fps Motion, and 3 Distinct SoundPool WAV Banks" width="100%" />
</p>

---

## Slash Commands & Included Skills

Use **`/m3e`** as a **universal short command** to import the entire Material 3 Expressive system at once—or trigger one of the compact part-specific commands (`~1.2 KB` each):

| Command / Skill | Scope | Best When You Want To... |
| :--- | :--- | :--- |
| **`/m3e`** *(Universal)* | **Full design system** | Import the complete Material 3 Expressive specification (themes, Bento UI, Haze glass, opaque sheets, 120fps, 3 WAV audio banks & gotchas) with one short command |
| `/m3e-theme` | Theme engine, palettes & typography | Implement 5 theme modes, Bento gradients, Light Mode parity, Web CSS variables & `Plus Jakarta Sans` (`tnum`) |
| `/m3e-ui` | Bento layouts, glass & components | Build screens with `Haze`/CSS glass docks, opaque blurred-backdrop sheets, wavy progress, `3s` holds & 120fps scroll |
| `/m3e-audio` | Procedural `SoundPool` & haptics | Synthesize 44.1 kHz WAV banks (`Droplet`, `Wood`, `Glass`), fix silent/harsh audio & wire sync previews |
| `/m3e-audit` | Full QA checklist & 6 Gotchas audit | Scan a codebase for `Monospace`, emojis, dev jargon, Light Mode bugs, modal bleed-through, or gesture hijacking |
| `/material-3-expressive-theme` | Full master spec + references | Direct alias to the complete multi-file spec (`SKILL.md`, `references/*`, `font_certs.xml`) |

---

## Using This Skill Across Coding Agents

All skills follow the open **`SKILL.md` Agent Skills standard** (compatible with slash commands out of the box), alongside dedicated command prompts (`commands/*.md`, `commands/gemini/*.toml`) and a Cursor `.mdc` rule (`adapters/cursor/`).

### Google Antigravity (Desktop, CLI & Android)

Every folder under `skills/` automatically registers as both an on-demand skill and a first-class `/<name>` slash command in Antigravity chat:

- **One-command Plugin Install (Desktop / CLI):**
  ```bash
  agy plugin install https://github.com/shreyansh-deb/material-3-expressive-theme
  ```
- **Manual Install (Desktop, Android, or Per-Project):**
  ```bash
  git clone https://github.com/shreyansh-deb/material-3-expressive-theme.git /tmp/m3e-theme

  # Option A — Global on Desktop / Linux / macOS:
  cp -r /tmp/m3e-theme/skills/* ~/.gemini/config/skills/

  # Option B — Global on Antigravity Android:
  cp -r /tmp/m3e-theme/skills/* /data/user/0/com.agy/files/.gemini/config/skills/

  # Option C — Checked into a single project workspace (shared with your team):
  mkdir -p .agents/skills && cp -r /tmp/m3e-theme/skills/* .agents/skills/
  ```
- **Invoke in chat:** `/m3e` *(full system)*, `/m3e-theme`, `/m3e-ui`, `/m3e-audio`, `/m3e-audit`, or `/material-3-expressive-theme`.

---

### Claude Code

Claude Code natively discovers `.claude/skills/<name>/SKILL.md` and turns each skill folder into a `/<name>` slash command (with `/reload-skills` if a session is already running):

```bash
git clone https://github.com/shreyansh-deb/material-3-expressive-theme.git /tmp/m3e-theme

# Personal (all projects):
mkdir -p ~/.claude/skills && cp -r /tmp/m3e-theme/skills/* ~/.claude/skills/

# OR project-scoped (inside your repo):
mkdir -p .claude/skills && cp -r /tmp/m3e-theme/skills/* .claude/skills/

# Optional — legacy flat commands format:
mkdir -p ~/.claude/commands && cp /tmp/m3e-theme/commands/*.md ~/.claude/commands/
```
- **Invoke in Claude Code:** Type `/m3e` *(full system)* or `/m3e-theme`, `/m3e-ui`, `/m3e-audio`, `/m3e-audit` (e.g., `/m3e` or `/m3e-ui SettingsScreen`), or ask naturally and Claude loads the matching skill automatically.

---

### OpenAI Codex CLI

Codex scans `.agents/skills/` (workspace or `~/.agents/skills/`) and `~/.codex/skills/` for `SKILL.md` skills, and `~/.codex/prompts/*.md` for prompt shortcuts:

```bash
git clone https://github.com/shreyansh-deb/material-3-expressive-theme.git /tmp/m3e-theme

# Recommended — Project or Global Agent Skills (shared standard with Antigravity & Cursor):
mkdir -p .agents/skills && cp -r /tmp/m3e-theme/skills/* .agents/skills/
# Or globally for all repos:
mkdir -p ~/.codex/skills && cp -r /tmp/m3e-theme/skills/* ~/.codex/skills/

# Optional — Custom Prompts (/prompts:m3e-*):
mkdir -p ~/.codex/prompts && cp /tmp/m3e-theme/commands/*.md ~/.codex/prompts/
```
- **Invoke in Codex:** Use `$m3e` *(full system)*, `/skills`, `/prompts:m3e` (or `/prompts:m3e-audit`), or describe your Android/Web UI task naturally.

---

### Gemini CLI

Gemini CLI loads custom TOML slash commands from `~/.gemini/commands/` or `<project>/.gemini/commands/`:

```bash
git clone https://github.com/shreyansh-deb/material-3-expressive-theme.git /tmp/m3e-theme

# Install /m3e-theme, /m3e-ui, /m3e-audio, /m3e-audit globally:
mkdir -p ~/.gemini/commands && cp /tmp/m3e-theme/commands/gemini/*.toml ~/.gemini/commands/

# Optional — append master architecture notes into workspace GEMINI.md or keep skills/ nearby:
mkdir -p .agents/skills && cp -r /tmp/m3e-theme/skills/* .agents/skills/
```
- **Invoke in Gemini CLI:** Run `/m3e` *(full system)*, `/m3e-theme`, `/m3e-ui`, `/m3e-audio`, or `/m3e-audit`.

---

### Cursor

Cursor supports **Agent Skills** (`SKILL.md` in `.cursor/skills/`, `.agents/skills/`, or `~/.cursor/skills/`) for `/` slash commands in Agent chat, as well as scoped `.cursor/rules/*.mdc` rules:

```bash
git clone https://github.com/shreyansh-deb/material-3-expressive-theme.git /tmp/m3e-theme

# Agent Skills (enables /m3e-theme, /m3e-ui, /m3e-audio, /m3e-audit):
mkdir -p .cursor/skills && cp -r /tmp/m3e-theme/skills/* .cursor/skills/

# Optional — Scoped .mdc Project Rule for Compose & Web files:
mkdir -p .cursor/rules && cp /tmp/m3e-theme/adapters/cursor/material-3-expressive-theme.mdc .cursor/rules/
```
- **Invoke in Cursor:** Type `/m3e` *(full system)*, `/m3e-ui`, or `/m3e-audit` in Agent chat, or `@material-3-expressive-theme` if using the `.mdc` rule.

---

## Core Specs at a Glance

| Pillar | What's Specified | Key Files |
| :--- | :--- | :--- |
| **Color & Themes** | 5 theme modes, 5 tonal Bento gradients, Light pastel inversion, `220ms` color morphing | [`tokens-and-typography.md`](skills/material-3-expressive-theme/references/tokens-and-typography.md) |
| **Typography** | Google Fonts (`Plus Jakarta Sans`, `Outfit`, `Space Grotesk`), GMS certs, `tnum` helper | [`font_certs.xml`](skills/material-3-expressive-theme/resources/font_certs.xml) |
| **Glass & Sheets** | `Haze` `Solid`/`Frosted`/`Transparent`, specular rims, `1.0f` opaque sheets + root blur | [`glass-sheets-and-components.md`](skills/material-3-expressive-theme/references/glass-sheets-and-components.md) |
| **Components** | `FloatingAdaptiveDock`, `ExpressiveSnackbar`, `ExpressiveSwitch`, `WavyProgressIndicator`, Glance widget, adaptive icon & splash | [`glass-sheets-and-components.md`](skills/material-3-expressive-theme/references/glass-sheets-and-components.md) |
| **Motion & Audio** | Peak Hz, `graphicsLayer` scale, scroll-safe 3s holds, 3 WAV `SoundPool` banks + haptics | [`motion-gestures-and-sound.md`](skills/material-3-expressive-theme/references/motion-gestures-and-sound.md) |
| **UX & Web Parity** | 3-col permission rows, auto-derived buckets, skippable onboarding, CSS variables + `backdrop-filter` | [`SKILL.md`](skills/material-3-expressive-theme/SKILL.md) |

### Common Pitfalls Prevented Out of the Box

- **Modal bleed-through** (`1.0f` opaque sheet surfaces + root Activity `14.dp` blur)
- **Silent or harsh audio** (`USAGE_MEDIA` `SoundPool`, `360–920 Hz` sweet spot, versioned WAV cache busting)
- **Stale sound profile preview** (synchronous profile state update before playing preview cue)
- **Broken Light Mode contrast** (100% dynamic tokens across every card, wireframe, and switch)
- **Cramped Bento pills & gesture hijacking** (full-width segmented bars + `touchSlop` scroll cancellation)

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
├── commands/                                       # Compact portable slash commands & prompts (~1-2 KB)
│   ├── m3e.md                                      # Universal full-system command
│   ├── m3e-theme.md                                # Claude Code (~/.claude/commands) & Codex (~/.codex/prompts)
│   ├── m3e-ui.md
│   ├── m3e-audio.md
│   ├── m3e-audit.md
│   └── gemini/                                     # Gemini CLI (~/.gemini/commands)
│       ├── m3e.toml                                # Universal full-system command
│       ├── m3e-theme.toml
│       ├── m3e-ui.toml
│       ├── m3e-audio.toml
│       └── m3e-audit.toml
├── adapters/
│   └── cursor/
│       └── material-3-expressive-theme.mdc         # Cursor scoped project rule
└── skills/
    ├── m3e/SKILL.md                                # /m3e universal shortcut (imports full system)
    ├── material-3-expressive-theme/                # Master full skill (/material-3-expressive-theme)
    │   ├── SKILL.md
    │   ├── references/
    │   │   ├── tokens-and-typography.md
    │   │   ├── glass-sheets-and-components.md
    │   │   └── motion-gestures-and-sound.md
    │   └── resources/
    │       └── font_certs.xml
    ├── m3e-theme/SKILL.md                          # /m3e-theme compact part skill
    ├── m3e-ui/SKILL.md                             # /m3e-ui compact part skill
    ├── m3e-audio/SKILL.md                          # /m3e-audio compact part skill
    └── m3e-audit/SKILL.md                          # /m3e-audit compact part skill
```

---

## License

MIT — see [`LICENSE`](LICENSE).

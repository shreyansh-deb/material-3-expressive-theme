---
description: "Build or upgrade the zero-asset procedural SoundPool + synced VibrationEffect haptic engine with USAGE_MEDIA playback, versioned WAV cache busting, 2-pole Butterworth low-pass filtering, 3 acoustically distinct WAV banks (Droplet, Wood, Glass), and synchronous profile previews. Trigger via /m3e-audio or when fixing silent, harsh, or identical UI sounds."
---

# /m3e-audio — Procedural SoundPool + Haptics Engine

Apply this workflow whenever creating, wiring, or fixing tactile UI audio & haptics. If `material-3-expressive-theme` is installed alongside this skill, inspect [motion-gestures-and-sound.md](skills/material-3-expressive-theme/references/motion-gestures-and-sound.md) for exact parameters.

## Steps

1. **Zero-Asset Offline-Safe WAV + `SoundPool` Pipeline:**
   - Synthesize **44,100 Hz, 16-bit mono PCM `.wav` files** (valid 44-byte RIFF/WAVE header) on `Dispatchers.IO` into a versioned cache folder (e.g., `context.cacheDir/sfx_v4/`), deleting all previous `sfx_v*` directories on startup whenever DSP synthesis changes.
   - Preload into Android `SoundPool.Builder().setMaxStreams(6)` configured with `AudioAttributes.USAGE_MEDIA` and `CONTENT_TYPE_SONIFICATION` (never raw `AudioTrack` or system touch-sound streams that mute silently).
   - Register `setOnLoadCompleteListener` to immediately replay any tap requested within `<= 450ms` while buffers are still loading.

2. **Mobile-Speaker Sweet-Spot DSP & Gain Curve:**
   - Keep fundamentals strictly inside **`360 Hz – 920 Hz`** (tones below 300 Hz disappear on phone speakers; unfiltered highs above 3 kHz screech).
   - Shape every waveform with a smooth **raised-cosine attack (`2ms–8ms`)** + natural exponential decay, pass through a **2-pole Butterworth low-pass filter (`Q = 0.7071`)** tuned per bank + `4ms` post-filter tail fade, and normalize peaks to **`0.55–0.65`**.
   - Default `soundVolume = 0.70f` and pass **`volume.pow(1.25f)`** to `SoundPool.play(...)` (avoid `volume * volume`, which makes lower slider levels inaudible).

3. **Generate 3 Acoustically Distinct WAV Banks (Separate Buffers, Not Rate Hacks):**
   - **`DROPLET` (`2,200 Hz` 2-pole LPF):** Organic water acoustics via smooth exponential pitch glides (`380 Hz -> 880 Hz` upward bubble resonance for primary actions, `340 Hz -> 560 Hz` toggle ON, `520 Hz -> 310 Hz` toggle OFF).
   - **`WOOD` (`1,800 Hz` 2-pole LPF):** Warm bamboo/marimba percussion combining a `4ms` band-passed noise mallet strike (`900 Hz – 1,400 Hz`), damped sine fundamental, and a `2.76x` marimba overtone at `0.22` amplitude with dry `35ms–65ms` decay and zero upward pitch sweep.
   - **`GLASS` (`2,900 Hz` 2-pole LPF):** Velvety frosted crystal shimmer using layered pure harmonics (`1.0x` + `2.42x` at `0.28` amplitude + `3.85x` at `0.10` amplitude) with a delicate `3ms` attack and airy `110ms–220ms` decay.

4. **Wire All 7 Controls + Synchronous Profile Preview Rule:**
   - Expose and wire: `playSoftTap()`, `playToggle(isOn)`, `playTabSelect(index)` (subtle pentatonic pitch climb across bottom tabs), `playPrimaryAction()`, `playComplete()` (warm mid-register dual-tone bloom `E5 -> B5`), `playDetentTick()` (slider notches, pager settles, `500ms` hold ticks), and `playUndoOrDelete()`.
   - **Synchronous Profile Preview Rule:** Tapping a sound profile pill (`Droplet`, `Wood`, `Glass`) MUST synchronously update the engine's active `SoundProfile` FIRST and immediately play that newly chosen profile's signature preview cue (never play the stale generic tap).
   - Pair every trigger with `VibrationEffect` (`EFFECT_TICK`, `EFFECT_CLICK`, `EFFECT_DOUBLE_CLICK` / double pulse; API 26–28 oneShot/waveform fallbacks) even when audio is muted (`!soundEnabled && hapticsEnabled`).

5. **Verify:** Inspect generated cache dir version, confirm audible distinct timbres across `Droplet` / `Wood` / `Glass` on device media volume, and verify zero silent/clipping transients.

## Target Scope

Apply to: $ARGUMENTS

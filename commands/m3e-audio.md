---
description: "Build or fix zero-asset procedural SoundPool + VibrationEffect haptics (USAGE_MEDIA, versioned WAV cache, 360-920 Hz Butterworth LPF, 3 distinct WAV banks Droplet/Wood/Glass, synchronous profile preview). Trigger via /m3e-audio."
---

# /m3e-audio — Procedural SoundPool & Synced Haptics

Read [motion-gestures-and-sound.md](skills/material-3-expressive-theme/references/motion-gestures-and-sound.md) when available, then implement:

1. **Reliable Cached WAV Pipeline (`Dispatchers.IO`):** Synthesize `44,100 Hz` 16-bit mono PCM `.wav` files (44-byte RIFF header) into a versioned cache dir (e.g., `cacheDir/sfx_v4/`), deleting old dirs on startup. Load into `SoundPool` (`maxStreams = 6`, `AudioAttributes.USAGE_MEDIA`, `CONTENT_TYPE_SONIFICATION`) with `setOnLoadCompleteListener` (`<= 450ms` early-tap replay guard).
2. **Phone-Speaker Sweet Spot (`360–920 Hz`):** Use `2–8ms` raised-cosine attacks + exponential decay, 2-pole Butterworth LPF (`Q = 0.7071`), `0.55–0.65` normalized peaks, `0.70f` default volume, and `volume.pow(1.25f)` playback curve.
3. **3 Distinct WAV Banks (Separate Buffers):**
   - `DROPLET` (`2,200 Hz` LPF): smooth exponential pitch glides (`380->880 Hz` bubble, `340->560 Hz` / `520->310 Hz` toggles).
   - `WOOD` (`1,800 Hz` LPF): `4ms` band-passed noise mallet strike (`900–1,400 Hz`) + damped sine + `2.76x` overtone (`0.22` amp), dry `35–65ms` decay, zero sweep.
   - `GLASS` (`2,900 Hz` LPF): pure harmonics (`1.0x + 2.42x @ 0.28 + 3.85x @ 0.10`), `3ms` attack, airy `110–220ms` decay.
4. **7 Cues, Sync Preview & Haptics:** Wire `playSoftTap()`, `playToggle()`, `playTabSelect()`, `playPrimaryAction()`, `playComplete()`, `playDetentTick()`, `playUndoOrDelete()`. On profile switch, update active `SoundProfile` **synchronously first** and immediately play the new profile's preview cue. Fire synced `VibrationEffect` (`TICK`/`CLICK`/`DOUBLE_CLICK`) even when audio is muted.

## Target Scope

Apply to: $ARGUMENTS

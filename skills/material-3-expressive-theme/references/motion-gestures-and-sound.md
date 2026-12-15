# 120fps Motion, Scroll-Safe Gestures & Procedural Tactile Audio

## 1. Display Refresh Rate & 120fps Rendering Rules

1. **Request Peak Refresh Rate (`MainActivity`):**
   When `performanceMode != PerformanceMode.LITE`, query `display.supportedModes`, filter modes
   matching current physical width/height (`physicalWidth x physicalHeight`), select the highest
   `refreshRate`, and assign `window.attributes.preferredDisplayModeId` so OEMs do not throttle
   Compose to 60Hz.
2. **Spring Specs (`CadenceMotionConfig`):**
   - `expressiveSpring()`: `DampingRatioMediumBouncy`, `StiffnessMediumLow` (when `animationsEnabled`
     and `performanceMode != LITE`; otherwise `DampingRatioNoBouncy`, `StiffnessHigh`).
   - `snappyDockSpring()`: `DampingRatioLowBouncy`, `StiffnessMedium` (press compress, dock pill,
     snackbar).
3. **Screen & Tab Transitions (`AnimatedContent`):**
   - Root (`Onboarding -> Main`): `fadeIn(220ms FastOutSlowInEasing) + scaleIn(0.96f)` togetherWith
     `fadeOut(150ms LinearOutSlowInEasing)`.
   - Bottom Dock Tabs (direction-aware Shared-Axis): `direction = if (target > initial) 1 else -1`;
     Enter = `fadeIn(170ms)` + `slideInHorizontally(200ms) { (it * 0.05f * direction).toInt() }` +
     `scaleIn(0.975f, 200ms)`; Exit = `fadeOut(110ms)` +
     `slideOutHorizontally(140ms) { (-it * 0.03f * direction).toInt() }`. Fall back to `None` in
     `LITE` or `disableAnimations`.
4. **Zero Per-Frame Recompositions & Scroll Hygiene:**
   - Every `LazyColumn`/`LazyRow` item uses a stable unique `key`, typed `contentType`, and
     `Modifier.animateItem(fadeInSpec = tween(180), placementSpec = spring(DampingRatioNoBouncy, StiffnessMediumLow), fadeOutSpec = tween(140))`.
   - Hoist one `rememberLazyListState()` per top-level tab so switching tabs preserves scroll state.
   - Defer press scale (`0.97f` `tactilePressScale`), FAB vertical dodge (`translationY`), and card
     hold fills strictly to `graphicsLayer { ... }` and `drawBehind { ... }` lambda reads.
   - Annotate UI models & state objects with `@Immutable` / `@Stable`; wrap scroll-derived flags in
     `derivedStateOf`; keep disk/audio I/O strictly on `Dispatchers.IO`.

---

## 2. Scroll-Safe High-Friction Hold Gestures (Anti-Accidental Tap)

Use this pattern whenever accidental single taps should NOT mark an item done (or bypass a lock)
inside a `LazyColumn`:

1. Remove `onClick` from the outer card container (`onClick = null`) so tapping blank space never
   triggers completion or logging.
2. Detect press-and-hold in `pointerInput(itemId)` using `awaitEachGesture` +
   `awaitFirstDown(requireUnconsumed = false)` without calling `change.consume()`:
   - Capture `downUptimeMs = SystemClock.uptimeMillis()` and `startPos = down.position`.
   - Loop `awaitPointerEvent(PointerEventPass.Main)`: break & cancel `isHolding` immediately if any
     change is consumed by a child (`Undo` button) or parent (`LazyColumn`), pointer releases, or
     `(change.position - startPos).getDistance() > touchSlop || change.positionChange().getDistance() > touchSlop`.
   - Use `rememberUpdatedState(...)` for completion state & callbacks so changing state doesn't
     restart `pointerInput` mid-hold.
3. Drive progress (`0f -> 1f`) inside `LaunchedEffect(isHolding, holdGestureNonce)` via wall-clock
   `withFrameNanos` (immune to system Animator Duration Scale = 0) writing into `Animatable(0f)`
   with `snapTo(progress)` so only `.drawBehind` sweep fill and the leaf `WavyProgressIndicator`
   Canvas invalidate per frame:
   - **Pending Habit (`3,000ms`):** Fire `playDetentTick()` + light haptic every `500ms` (buckets
     `1..5`); at `1f` fire `playHabitComplete()` and commit; on early cancel spring cleanly back to `0f`.
   - **Completed Row Protection (`1,500ms` hold or explicit `Undo` button):** Single taps never
     uncheck; either hold `1.5s` or tap a dedicated circular `Undo` icon button (`playUndoOrDelete()`).
   - **Quick-Tap Micro-Hint (`< 350ms`):** Play `playSoftTap()` and briefly swap subtitle via
     `AnimatedContent` to `"Hold 3s to complete"` (or `"Hold 1.5s or tap Undo"`) for `1.6s`.

---

## 3. Procedural `SoundPool` + Haptics Lockstep Engine

Generate tactile feedback procedurally on `Dispatchers.IO` with **zero external `.mp3`/`.ogg` assets**:

- **Pipeline:** Synthesize 44,100 Hz 16-bit mono PCM buffers with raised-cosine attack (`2–8ms`) +
  exponential decay -> 2-pole Butterworth low-pass filter per bank (`Q = 0.7071`; `2,200 Hz` Droplet,
  `1,800 Hz` Wood, `2,900 Hz` Glass) -> `4ms` post-filter tail fade -> normalize peak (`0.55..0.65`) ->
  write 44-byte RIFF/WAVE headers into `cacheDir/<versioned_sfx_dir>/` -> preload into `SoundPool`
  (`maxStreams = 6`, `AudioAttributes.USAGE_MEDIA`, `CONTENT_TYPE_SONIFICATION`) with
  `setOnLoadCompleteListener` replay guard (`<= 450ms`) so first-frame taps aren't dropped.
- **Gain Curve:** Default `soundVolume = 0.70f`; pass `volume.pow(1.25f)` to `SoundPool.play(...)`
  so lower slider levels remain clearly audible on small mobile speakers without harsh clipping.
### 3 Acoustically Distinct WAV Banks & Interaction Palette

Generate separate WAV banks per profile off the main thread (`Dispatchers.IO`) rather than tweaking playback rate on one sound:

- **`DROPLET` (Water Acoustics — `2,200 Hz` 2-pole LPF):**
  * Smooth exponential pitch glides (`380 Hz -> 880 Hz` upward bubble resonance for primary actions / droplets, `340 Hz -> 560 Hz` toggle ON, `520 Hz -> 310 Hz` toggle OFF).
- **`WOOD` (Bamboo / Marimba Percussion — `1,800 Hz` 2-pole LPF):**
  * Combines a `4ms` band-passed noise mallet strike (`900 Hz – 1,400 Hz`), damped sine fundamental, and a `2.76x` marimba overtone at `0.22` amplitude with dry `35ms–65ms` decay and zero upward pitch sweep.
- **`GLASS` (Velvety Frosted Crystal — `2,900 Hz` 2-pole LPF):**
  * Layered pure harmonics (`1.0x` + `2.42x` at `0.28` amplitude + `3.85x` at `0.10` amplitude) with a delicate `3ms` attack and airy `110ms–220ms` decay so highs shimmer softly and never pierce or sound metallic.

**7 Interaction Triggers (Phone-Speaker Sweet Spot `360–920 Hz`, `2–8ms` raised-cosine attack, `0.55–0.65` WAV peaks):**
1. `playSoftTap()`: Cushioned tap (`32ms`–`45ms`), `EFFECT_TICK`.
2. `playToggle(isOn)`: Directional ON/OFF pair (`45ms`–`60ms`), `EFFECT_CLICK`.
3. `playTabSelect(index)`: Pentatonic progression across bottom tabs (`440 Hz` A4, `494 Hz` B4, `554 Hz` C#5, `659 Hz` E5), `EFFECT_TICK`.
4. `playPrimaryAction()` / droplet action: Signature upward bubble/mallet/crystal cue per active bank (`80ms`–`140ms`), `EFFECT_CLICK`.
5. `playComplete()`: Warm mid-register dual-tone bloom (`E5 -> B5` staggered `65ms`, `220ms`–`260ms`), gentle double-pulse (`EFFECT_DOUBLE_CLICK`).
6. `playDetentTick()`: Ultra-short precision watch-crown tick (`16ms`), `EFFECT_TICK` (slider steps, pager settles, `500ms` hold ticks).
7. `playUndoOrDelete()`: Soft downward muted two-note cue (`75ms`), `EFFECT_TICK`.

**Profile Preview Rule:** Tapping a sound profile chip in Settings must synchronously update the active `SoundProfile` inside the sound engine FIRST and immediately play that newly selected profile's signature preview cue (never fire the old profile's generic click).

Lockstep `HapticsEngine` still triggers its synced `VibrationEffect` (`EFFECT_TICK` / `EFFECT_CLICK` / double-pulse; `HapticFeedback` fallback below API 29) when `hapticsEnabled == true` even if `soundEnabled` is muted.

---

## 4. Common UI & Audio Gotchas

- **Modal bleed-through:** Applying `Haze` or semi-transparent backgrounds to `ModalBottomSheet` lets unblurred background cards show through forms; keep sheets `1.0f` opaque and blur the root screen behind them instead.
- **Silent or harsh audio:** Raw `AudioTrack` or system touch-sound audio fails silently; sub-300 Hz vanishes on phone speakers; unfiltered >3 kHz highs screech. Always use `SoundPool` on `USAGE_MEDIA` with `360–920 Hz` cached WAVs and bump cache directory versions on every DSP change.
- **Stale profile preview:** Playing a button's default click sound before updating the active profile makes switching between `Droplet`, `Wood`, and `Glass` sound identical.
- **Broken Light Mode:** Hardcoded dark hex colors inside onboarding cards, preview tiles, or sheet containers break Light contrast; derive all colors dynamically from theme tokens.
- **Cramped Bento cards:** Placing 4-option segmented pills inside narrow 2-column Bento tiles causes messy wrapping; place multi-segment controls inside full-width cards or opaque modal sheets.
- **Gesture hijacking:** Naive long-press handlers inside a `LazyColumn` ruin scrolling; cancel hold state immediately when pointer travel exceeds `viewConfiguration.touchSlop`.

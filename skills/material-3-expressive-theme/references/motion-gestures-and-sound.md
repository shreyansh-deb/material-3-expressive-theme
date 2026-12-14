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

- **Pipeline:** Synthesize 44,100 Hz 16-bit mono PCM buffers -> 2-pole Butterworth low-pass filter
  at `2,200 Hz` (`Q = 0.7071`) -> 4ms tail fade -> normalize peak (`0.45..0.62`) -> write 44-byte
  RIFF/WAVE headers into `cacheDir/<versioned_sfx_dir>/` -> preload into `SoundPool` (`maxStreams = 6`,
  `AudioAttributes.USAGE_MEDIA`, `CONTENT_TYPE_SONIFICATION`) with `setOnLoadCompleteListener`
  replay guard (`<= 450ms`) so first-frame taps aren't dropped.
- **Gain Curve:** Default `soundVolume = 0.70f`; pass `volume.pow(1.25f)` to `SoundPool.play(...)`
  so lower slider levels remain clearly audible on small mobile speakers without harsh clipping.
- **3 Sound Profiles:** Shift pitch multiplier across `WOOD` (`0.94`, `0.9x` 2nd + `0.05` 3rd harmonic), `DROPLET` (`1.00`), and `GLASS` (`1.05`, `1.1x` 2nd + `0.04` 3rd harmonic) — all capped under the `2,200 Hz` low-pass filter so highs stay velvety.
- **Mobile-Speaker Sweet-Spot Palette (`360–920 Hz`):**
  1. `playSoftTap()`: Cushioned pop `480 -> 310 Hz` over `32ms`, peak `0.52`, synced `EFFECT_TICK`.
  2. `playToggle(isOn)`: Wooden bubble switch `420 -> 640 Hz` (`ON`, `0.58`) / `540 -> 360 Hz`
     (`OFF`, `0.54`) over `50ms`, synced `EFFECT_CLICK`.
  3. `playTabSelect(index)`: Pentatonic felt-marimba `440` (`A4`), `494` (`B4`), `554` (`C#5`),
     `659 Hz` (`E5`) with `0.18` 2nd harmonic over `65ms`, peak `0.56`, synced `EFFECT_TICK`.
  4. `playHydrationDroplet()`: Exponential upward bloop `420 -> 860 Hz` over `80ms` with subtle
     2nd-harmonic bubble resonance, peak `0.62`, synced `EFFECT_CLICK`.
  5. `playHabitComplete()`: Ascending warm kalimba two-note chime (`659 Hz E5 -> 987 Hz B5`,
     staggered `65ms`, `260ms` bloom/decay), peak `0.62`, synced `EFFECT_DOUBLE_CLICK`.
  6. `playDetentTick()`: Watch-crown micro-tick `520 -> 360 Hz` over `16ms`, peak `0.45`, synced
     `EFFECT_TICK` (for slider steps, pager settles, 500ms hold ticks).
  7. `playUndoOrDelete()`: Soft downward thud `520 -> 360 Hz` over `75ms`, peak `0.54`, synced
     `EFFECT_TICK`.
- Lockstep tactile feedback (`HapticsEngine`) still triggers its haptic pulse when `hapticsEnabled`
  is true even if `soundEnabled` is muted.

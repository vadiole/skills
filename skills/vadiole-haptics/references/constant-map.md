 # Downgrades, platform-only constants and authored effects

## ViewCompat downgrades

The first column is the API level that added the constant. Below it, `ViewCompat` substitutes:

| Below API | Constant | Becomes |
|---|---|---|
| 34 | `DRAG_START` | `LONG_PRESS` |
| 34 | `TOGGLE_ON`, `SEGMENT_TICK`, `GESTURE_THRESHOLD_ACTIVATE` | `CONTEXT_CLICK` |
| 34 | `TOGGLE_OFF`, `SEGMENT_FREQUENT_TICK`, `GESTURE_THRESHOLD_DEACTIVATE` | `CLOCK_TICK` |
| 30 | `REJECT` | `LONG_PRESS` |
| 30 | `CONFIRM`, `GESTURE_START` | `VIRTUAL_KEY` |
| 27 | `TEXT_HANDLE_MOVE`, release constants | none |

Compose dispatches through `ViewCompat`, so a `HapticFeedbackType` gets the same downgrades. `LongPress` and `TextHandleMove` exist since Compose 1.0, the other types since 1.8, `KeyboardTap` since 1.9.

`SEGMENT_FREQUENT_TICK` is specified as very soft, and a device that can't vibrate that softly may play nothing. It suits a texture, not a moment's only cue.

## Constants an app never calls

| Constant | Who plays it |
|---|---|
| `CLOCK_TICK` | `ViewCompat`, as the below-34 fallback for `SEGMENT_FREQUENT_TICK` |
| `TEXT_HANDLE_MOVE` | platform text fields, on a handle or cursor move |
| `CONTEXT_CLICK` | the platform, on a handled right-click or stylus-button click |
| `KEYBOARD_TAP`, `KEYBOARD_PRESS`, `KEYBOARD_RELEASE` | IME apps. An in-app keypad plays `VIRTUAL_KEY`, with no release tick |

## Authored effects

A primitive composition needs the `VIBRATE` permission, which constants don't.

- **A support check and a fallback, never silence for an important moment.** One unsupported primitive silences the whole composition. `areAllPrimitivesSupported` is reliable from API 31; the fallback is a predefined effect, and below the guard the constant for the moment's meaning.
- **`USAGE_TOUCH` on every custom touch effect.** It routes the effect through the user's touch-feedback setting like the constants. The `VibrationAttributes` overload is API 33, which sets the guard.
- **Distinct pulses inside one composition sit at least 50 ms apart.** The actuator rings 20 to 50 ms after each pulse, so closer ones blur into one buzz. This spaces pulses within one effect, not separate events: a press and its release each play.
- **An effect longer than 25 ms is gated or sets `FLAG_PIPELINED_EFFECT`.** Otherwise a new call cuts it off. Shorter effects replace or pipeline by themselves.

```kotlin
if (Build.VERSION.SDK_INT >= 33) {
    val effect = if (vibrator.areAllPrimitivesSupported(PRIMITIVE_TICK)) {
        VibrationEffect.startComposition()
            .addPrimitive(PRIMITIVE_TICK, 0.8f)
            .addPrimitive(PRIMITIVE_TICK, 0.8f, 90)
            .compose()
    } else {
        VibrationEffect.createPredefined(VibrationEffect.EFFECT_DOUBLE_CLICK)
    }
    vibrator.vibrate(effect, VibrationAttributes.createForUsage(VibrationAttributes.USAGE_TOUCH))
} else {
    ViewCompat.performHapticFeedback(view, HapticFeedbackConstantsCompat.CONFIRM)
}
```

| Primitive (API) | Character |
|---|---|
| `PRIMITIVE_CLICK` (30) | sharp, crisp |
| `PRIMITIVE_TICK` (30) | light, crisp, meant for repetition |
| `PRIMITIVE_LOW_TICK` (31) | low-frequency tick |
| `PRIMITIVE_THUD` (31) | downward, with reverberation |
| `PRIMITIVE_SPIN` (31) | spinning momentum |
| `PRIMITIVE_QUICK_RISE`, `PRIMITIVE_SLOW_RISE`, `PRIMITIVE_QUICK_FALL` (30) | rising or falling movement |

- Without `hasAmplitudeControl()`, any non-zero amplitude plays at 100%, so an amplitude ramp collapses to full strength.
- `scale = 0` means barely felt, not off.
- Android 16 adds `VibrationEffect.Builder` with `Preset` (`PRESET_CLICK`, `PRESET_TICK`, `PRESET_LOW_TICK`), which falls back automatically. `WaveformEnvelopeBuilder` has no fallback.

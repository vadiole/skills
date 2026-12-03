---
name: vadiole-haptics
description: Use when adding, choosing, tuning or reviewing a haptic or vibration on Android, or deciding whether an interaction vibrates at all. Not for press visuals or hit areas.
metadata:
  author: vadiole
  version: 1.0.0
---

The idea is to elevate the experience by using haptics as an extra channel of communication with the user.

# Haptics

A haptic is a scarce signal: each one added dilutes the rest and makes the app feel buzzy. So the first decision is whether the moment vibrates at all, and the default is **silent**. A haptic marks a change the user's own touch caused, once, at the instant it happens, with the platform constant that names its meaning.

## Should this vibrate?

**Silent** when any of these holds. The first match ends the question.

1. **A platform component already plays it.** `combinedClickable` long-click (its `hapticFeedbackEnabled = true` default plays `LongPress`), View long-click, text selection handles, the system IME, M3 `TimePicker`. A second call doubles the pulse.
2. **The user's touch didn't cause it.** Data arriving, a programmatic change, auto-advance, a refresh finishing, mouse or keyboard input, and a restore after rotation, process death or returning to a screen. A pulse with no touch behind it reads as a malfunction.
3. **A plain tap with its result on screen.** Buttons, list items, tabs, navigation, opening a sheet or dialog, Share, Copy, and a button's press-down and release. A tap that navigates or starts an action stays here even if it also marks an item selected. The screen already confirms it and platform taps are silent, so a ticking button feels foreign. A haptic call in an `onClick` or `onCheckedChange` is the tell.
4. **A selection control.** Switch, checkbox, radio, filter chip, segmented control, whether Material or the design system's own. The visual state change is the confirmation, and the platform versions are silent, so a ticking one behaves unlike the same control in other apps.
5. **Decoration or choreography.** Travel, glow, sparkle, particles, progress, loading, sound peaks, a sheet, dialog or card settling. An animation is not evidence that a haptic is needed.
6. **Nothing changed.** Re-selecting the selected option, a toggle whose write failed, a value clamped at its end. The pulse would claim a change that didn't happen, so the state check comes before the haptic.
7. **Continuous, with no discrete step.** Scrolling, a fling without detents, every drag sample, typing in a text field. Continuous pulses become a numbing buzz.
8. **Another haptic owns this moment.** One perceived moment gets one pulse: the more specific cue plays and the generic one is skipped. Two haptic calls reachable from one event are the tell.
9. **The gesture isn't claimed yet.** Under touch slop, on the wrong axis, a touch that only stops a fling. A tick before the claim makes a horizontal wheel tick during a vertical page scroll.

**May vibrate** only for:

- a value changing in place on a custom control with no stock counterpart: a stepper, a rating, a dial
- a discrete step or detent passing under the finger
- a drag crossing a threshold, in either direction
- a long press that performs an action, or an item lifting for drag-and-drop, when no platform component plays it. One cue per hold: `LongPress` or `DRAG_START`, never both
- press and release of a hero object the design names (a squishy reward object) or of a press-and-hold target, for a real press only: inside the shape and within slop
- a key of an in-app keypad that replaces the system IME (PIN pad, dial pad), the one frequent tap that gets a tick
- the outcome of an action the user started and is watching a pending state for (a claim, a purchase). A result with no pending state is a plain tap
- an object the user's action sent somewhere landing visibly later than the tap (a flying item reaching its dock). Tap and landing are two moments, so each can have its pulse
- one cue on a signature moment the design or the user names (a reward reveal). A screen entrance, dialog, success screen or empty state isn't one by default

The list permits a haptic and never requires one: a missing haptic is not a defect, anything on neither list stays silent, and a screen with none is a valid result.

When every use of a shared control is on the list, the haptic lives inside the control, so a call site can't stack a second pulse.

A haptic whose intensity keeps swinging between too soft and too hard sits on the wrong moment. Remove it instead of trying another value.

## Which constant

A product has to have one haptic vocabulary, so the same meaning feels the same on every screen: continue the one the project has. With none, platform constants cover everything, need no permission and follow the system setting and the device's tuning. An authored effect is for a signature moment that the design or the user names and no constant expresses, and it never spreads to ordinary interactions.

| Meaning | Constant |
|---|---|
| Action succeeded / failed | `CONFIRM` / `REJECT` |
| Toggle on / off | `TOGGLE_ON` / `TOGGLE_OFF` |
| Selection among a few options, one discrete step | `SEGMENT_TICK` |
| Dense steps (wheel, roller, minutes, percent) | `SEGMENT_FREQUENT_TICK`, in place of `CLOCK_TICK` |
| Drag crosses threshold / crosses back | `GESTURE_THRESHOLD_ACTIVATE` / `GESTURE_THRESHOLD_DEACTIVATE` |
| Drag-and-drop pickup | `DRAG_START` |
| Long press that performs an action | `LONG_PRESS` |
| In-app keypad key | `VIRTUAL_KEY` |

- **The constant is picked by meaning, never by how it feels on one device.** Devices tune each constant to its meaning, so `CONFIRM` on a toggle or a threshold feels wrong on another device.
- **Compose `HapticFeedbackType` has the same names in camel case, minus `DragStart` and `GestureThresholdDeactivate`.** Those go through `ViewCompat.performHapticFeedback(LocalView.current, HapticFeedbackConstantsCompat.DRAG_START)`.
- **View code calls `ViewCompat.performHapticFeedback` too.** It downgrades a constant newer than the device, where a raw `View.performHapticFeedback` plays nothing.
- **Touch feedback never uses `createOneShot` or `vibrate(ms)`.** A timed vibration rings on after the input and feels buzzy, and no haptic beats a buzzy one.

[references/constant-map.md](references/constant-map.md) holds the downgrade each constant gets below API 34, the constants only the platform plays, and the support check, fallback and spacing an authored effect needs. Open it when minSdk is below 34, a constant isn't in the table, or the code builds a `VibrationEffect`.

## When it fires

- **At the visible consequence, synchronously from the input or state handler.** Perceived quality drops sharply once tactile latency passes 70 to 100 ms, so no added work sits between the event and the call.
- **From an event handler, never from composition or a `LaunchedEffect` keyed on changing state.** Recomposition and re-keying replay it.
- **On the gesture's lifecycle, not its samples.** `DRAG_START` on the first move past slop, not on down; a threshold haptic on the crossing, re-armed only after crossing back.
- **On a real value change, at most once per event.** Several ticks in one frame feel like one, so a move that crosses three detents gets one tick.
- **With no time-based spacing between ticks.** The vibrator service lets the latest touch tick replace a pending one, so nothing queues or lags, and a throttle only silences real touches.
- **`CONFIRM` when the result lands, never before success is known.** The failure path plays `REJECT` instead.
- **Inside a choreography, from its state machine at the moment the cue marks, never from a timer that imitates the animation.** A timer drifts when the visual is retuned, and coroutine `delay()` isn't scaled when animations are off. The cue's offset is its own constant, so retuning a visual doesn't drag the cue with it.
- **Reduced motion keeps the haptic, on the frame the state changes.** It removes movement, not the signal that the action is done, and with animations off the cue is the moment's only confirmation.

## Settings

- **Product UI never reads `HAPTIC_FEEDBACK_ENABLED`, gates on `hasVibrator()`, or uses bypass flags or `USAGE_ACCESSIBILITY`.** The system applies the setting itself (the key is deprecated since API 33), a missing vibrator makes the call a no-op, and a bypass overrides a user who turned haptics off.
- **Haptics-tester and demo code shows how to produce an effect, never whether a product interaction vibrates.** Every control in a tester exists to vibrate, and testers bypass settings on purpose to check the motor.

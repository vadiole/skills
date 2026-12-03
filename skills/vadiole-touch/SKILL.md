---
name: vadiole-touch
description: Use when building anything a finger presses or drags in Compose, or fixing a missing or square ripple, a small tap target, late press feedback or a drag that jumps. Not for haptics or TalkBack.
metadata:
  author: vadiole
  version: 1.0.0
---

The idea is to make the UI easy to use and satisfying to interact with.

# Touch

A high-quality touch interaction is immediate, consistent, forgiving, continuous and direct.

## Press direction

A product has one press direction on every embedded control (rows, buttons in content, chips): shrink, grow, plain ripple, ripple + shrink or ripple + grow. A shrinking button beside a growing chip reads as two products. A project that has a direction continues it. Otherwise, plain ripple suits a platform-native product built from lists, rows and menus, scale without a ripple suits a custom-styled product with no platform look, and shrink against grow is the brand's choice.

Two cases look like a second direction but aren't:

- A floating or standalone element (a FAB, a hero object) may grow in a shrink product, because an object above the content lifting toward the finger reads as physical.
- A target whose drawn shape a ripple can't follow (artwork, a canvas object) keeps the product's scale and drops only the ripple.

## Press feedback

When choosing press values or building the shared press modifier, read [references/press-feedback.md](references/press-feedback.md) for reference values per direction, pressed ripple alphas, the modifier order and the multi-shape mask.

- **Every interactive element takes the product's feedback from one shared press modifier**, tappable text and custom-drawn targets included. One element without feedback reads as broken or disabled, and with one source the direction, scale, timing and ripple alpha can't drift between components.
- **Ripple directions use the platform ripple**: `ripple()`, or `createRippleModifierNode` when colour and alpha come from the surface. A flat pressed tint has no origin and no motion, and a hand-rolled ripple loses the touch-point origin, state layers and theming.
- **Press scale is chosen by edge travel on the widest control, not by the factor.** 0.96 sounds small but moves each edge of a 360dp button by about 7dp, which reads as too deep.
- **Press scale on a standard control is a tween**: a short decelerating press-in and a longer release. A spring's soft start reads as lag on press-in. Release waits for press-in to finish, so a quick tap still shows the full press. A cancel doesn't wait, because the finger has left for a scroll and a finished press would flash under it.
- **The release awaits the press-in animation, never a `delay()` of its duration.** `delay()` and raw `withFrameNanos` ignore the animator duration scale, while `animate*AsState` and `Animatable` jump to their end values at scale 0, so press animations need no reduced-motion branch.
- **A toy-like hero object can squish with springs**: no-bounce down, bouncy up, retargeting from the live value so a press mid-bounce never jumps. Its motion is physical and interruptible, unlike a control acknowledging a tap.
- **Press feedback starts on pointer-down, even inside a scrolling container.** Inside one, `clickable` holds `PressInteraction.Press` for the tap timeout (about 100ms) to tell a tap from a scroll, so ripple and scale lag behind the finger. A pointer-input node emits `Press` on `changedToDownIgnoreConsumed()` to a separate interaction source that the indication and press scale read, and cancels in the Final pass once a scroll consumes the change with movement or the finger passes `touchSlop`. The brief flash when a scroll starts is the accepted cost of an instant tap.
- **Press and exit animations write separate layers.** A button that leaves the screen on press jumps when the exit takes over a scale the press is still writing.
- **Plain controls make no haptic on press or release.** The screen already confirms the tap, and platform taps are silent, so a ticking button feels foreign.

## Ripple

- **Ripple colour and alpha come from the surface under it.** The default pressed alpha (about 0.10) disappears on light and accent fills. Those take the on-colour at a higher alpha than neutral fills, and a selected chip flips its ripple with its fill.
- **The ripple follows the visible shape: `clip(shape)` before the indication.** `bounded = true` clips to layout bounds only, so without the clip the ripple paints a rectangle past rounded corners.
- **Bounded ripples start at the touch point.** A custom press that emits `PressInteraction.Press` with `Offset.Zero` or the centre grows every ripple from the wrong place.
- **Several shapes that read as one control share one ripple, masked to the union of their outlines.** Per-shape ripples each start from their own box instead of the finger.
- **A ripple the container clips gets a smaller radius, and the container keeps its clip.** The clip exists for the container's other content. The radius is at most `min(width, height)/2 − inset` of the space the ripple lives in.

## Hit areas

When a touch zone must differ from the drawn bounds, read [references/hit-areas.md](references/hit-areas.md) for the recipes: a zone larger than its visual, custom-drawn targets and Views.

- **A target keeps its design size, and Compose core extends it.** Any pointer-input node smaller than `LocalViewConfiguration.minimumTouchTargetSize` (48dp) already counts a finger within `(48dp − size)/2` of its edge as a hit, while padding or `minimumInteractiveComponentSize()` changes the layout the designer drew. Material3 components reserve 48dp themselves, and `LocalMinimumInteractiveComponentSize provides 0.dp` returns them to their design size. Views get no automatic extension.
- **A clipping parent of 48dp or more cuts the extension at its edge.** `clip(shape).clickable` still extends, but a small target flush against the edge of a clipped card or bar loses its outer extension there.
- **Near neighbours resolve by distance, not z-order.** A hit inside a clip beats one outside it, a direct hit beats any near hit, and among near hits the closest edge wins. Z-order only breaks exact ties, so a target expanded into a direct hit swallows its neighbour's near-hit zone.
- **The touch area grows into dead space beside a target and trims only where a neighbour's zone starts**, because empty space beside a control is where the finger lands. An edge icon button takes the margin to the screen edge at full bar height, and a back button covers the edge up to the title.
- **The indication stays on the visual while the zone grows.** An icon's ripple is a fixed-radius circle on the icon's centre however asymmetric its touch padding is, because the ripple marks the icon, not the zone.
- **Finger expansion is a scoped `LocalViewConfiguration` with a larger `minimumTouchTargetSize` when symmetric, and a clickable node larger than its visual when asymmetric.** `touchBoundsExpansion` looks like the asymmetric API but applies to stylus and eraser only. The scoped configuration changes no layout, adds a near-hit zone that neighbours split by distance, and applies to every descendant, so it wraps the one target.
- **A custom-drawn target hit-tests its visible shape plus a margin**, never the transparent padding of an image.
- **Transforms move the hit area.** `graphicsLayer` rotation, offset and scale apply to hit testing, so the content inside the clickable is rotated or offset, never the clickable. Press scale pivots on the visual centre so asymmetric touch padding doesn't make the icon drift.

Reference instance: a search control and a fast-scroll thumb extend into the dead margins around them and trim only where they meet a neighbour. A hero object's zone reaches 16dp past its drawn shape.

## Gesture ownership

- **The state that decides ownership is read at down and latched for the whole gesture**: is the sheet open, is the down in the thumb or edge zone, is it on an existing item. A sheet closed at down ignores the whole gesture, so drift after a long-press that opened it can't be read as a drag that snaps it shut.
- **Movement after a long-press fires doesn't cancel what it started.** The action already happened, and the drift is the hand settling.
- **A parent redirect keeps the gesture whole.** The parent records the down without consuming, and once slop is crossed and the gesture qualifies, hands it to the target as if the target had received the original down, so the target needs no special mode.
- **A draggable near a screen edge reserves its area with `Modifier.systemGestureExclusion()`**, or the system back gesture steals it. The system honours at most 200dp per edge, so the exclusion covers the handle, not the whole edge.

## Dragging

- **A grabbed element keeps its offset from the finger, calibrated at the first move past slop.** Calibrating at down snaps the element by the slop distance on the first drag frame.
- **The offset re-anchors whenever the mapping changes mid-gesture.** A parent taking over at slop resets its baseline to the current position, and a change in drag precision or axis re-baselines from where the finger is now.
- **Tapping a track jumps the thumb there, and grabbing the thumb keeps the offset.** The tap asks for a position and the grab is a hold.
- **Soft bounds resist instead of stopping dead.** An overshoot `x` past the edge displays as `(1 − 1/(|x|·c/d + 1))·d`, where `d` is the dimension being dragged. Release velocity maps through the same curve's derivative, `v·c/(|x|·c/d + 1)²`, so the settle starts from the speed the user sees. Reference `c = 0.15`.
- **Grabbing a surface that is opening or settling cancels the animation and takes over from its current value.** Waiting for it to finish reads as the app ignoring the finger.
- **A dismissing surface is touch-transparent**, so taps reach the content it uncovers, and tapping its trigger again reverses the close.

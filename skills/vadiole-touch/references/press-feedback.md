# Press feedback: reference values and modifier order

Open when choosing values for a press direction, or when building the shared press modifier.

## Reference values per direction

These are instances from shipped products, not rules. Whatever values a product picks stay constant across it.

| Direction | Instance | Scale | Timing |
|---|---|---|---|
| Ripple + shrink | Compose app, every standard control | 0.988 | press-in 80ms, release 180ms, both decelerate `1 − (1 − t)²` |
| Grow | Views app, standard press | 1.035 | 80ms / 180ms, same curve |
| Ripple + grow | Views app, floating button | 1.16 | spring in the source; use the 80ms / 180ms tween, since press feedback is tween-driven |
| Hero squish (exception) | Compose app, toy object | 0.95 | down `Spring.DampingRatioNoBouncy` / `StiffnessMedium`; up damping 0.5 / `StiffnessMediumLow`, overshoots past 1 |

- 0.988 came from cutting a 0.96 dip to 30% of its depth. The 0.96 version, with a press spring and a 100ms minimum hold, felt delayed and too deep.
- The hero squish is a draw-time `scale` with the pivot on the object's centre, so the hit area doesn't shrink under the finger.

Pressed ripple alpha in the Compose app (judged on a dark theme only):

| Surface under the ripple | Ripple colour | Pressed alpha |
|---|---|---|
| Plain background | content colour | 0.10 |
| Neutral fill | content colour | 0.14 |
| Light or accent fill | on-accent colour | 0.22 |

Icon-button ripple radius inside a 48dp bar: 20dp, so it isn't cut by the bar's clip.

## Modifier order for one press surface

```
pressScale -> clip(shape) -> background -> indication(source, ripple) -> clickable(interactionSource = source, indication = null)
```

The clickable draws no indication of its own, so the ripple can sit inside the clip while press scale wraps the whole surface.

## One ripple across several shapes

The mask is a `Path` of every shape's outline, built once per size in `drawWithCache`. It is filled for the background and applied with `clipPath` to the content, which includes the ripple drawn by the inner `indication`. One clickable and one indication cover the group, so the ripple starts from the finger and shows only inside the shapes.

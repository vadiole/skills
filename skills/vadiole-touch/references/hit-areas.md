# Hit areas: expansion recipes

Open when a target's touch zone must differ from its drawn bounds. The hit-testing rules behind these recipes are verified against androidx-main `aa57cf0` (`compose/ui/ui/.../node/`). The two snippets are Compose translations of a Views design, consistent with those rules but not exercised in a project.

## Symmetric expansion for fingers

```kotlin
@Composable
fun ExpandedTouchTarget(minSize: Dp, content: @Composable () -> Unit) {
    val base = LocalViewConfiguration.current
    val expanded = remember(base, minSize) {
        object : ViewConfiguration by base {
            override val minimumTouchTargetSize: DpSize = DpSize(
                minSize.coerceAtLeast(base.minimumTouchTargetSize.width),
                minSize.coerceAtLeast(base.minimumTouchTargetSize.height),
            )
        }
    }
    CompositionLocalProvider(LocalViewConfiguration provides expanded, content = content)
}
```

`minSize` is the total target size, not the amount added.

## Asymmetric expansion: a node larger than its visual

The layout measures the pointer-input node larger, places it at the negative offset and reports the original size. Padding brings the visual back to its drawn size:

```kotlin
fun Modifier.touchArea(start: Dp = 0.dp, top: Dp = 0.dp, end: Dp = 0.dp, bottom: Dp = 0.dp): Modifier =
    layout { measurable, constraints ->
        val s = start.roundToPx()
        val t = top.roundToPx()
        val e = end.roundToPx()
        val b = bottom.roundToPx()
        val placeable = measurable.measure(constraints.offset(s + e, t + b))
        layout(placeable.width - s - e, placeable.height - t - b) {
            placeable.placeRelative(-s, -t)
        }
    }

Modifier
    .size(24.dp)
    .touchArea(end = 16.dp, top = 12.dp, bottom = 12.dp)
    .clickable(interactionSource = source, indication = null, onClick = onClick)
    .padding(end = 16.dp, top = 12.dp, bottom = 12.dp)
    .indication(source, ripple(bounded = false, radius = 20.dp))
```

- The parent still lays out a 24dp child. A non-clipping parent doesn't limit the larger node, and a clipping parent of 48dp or more cuts it at the clip edge.
- `placeRelative` and `padding(start, end)` mirror together in RTL.
- The press position arrives in the larger node's coordinates. An unbounded ripple is centred and ignores it. A bounded ripple on the inner visual needs the position shifted by the start and top padding before it reaches the indication.
- When you own the parent, the same idea is a bigger clickable parent with the visual unchanged inside it: `clickable` on the outer area with a shared interaction source, `clip(shape)` and `indication` on the inner visual.

## Custom-drawn targets

A canvas that draws several objects owns one `pointerInput` and hit-tests each object's shape plus a margin. Hit-test shapes are built once per size in a remembered holder, because the handler runs on every move.

## Views

A View pads into dead space with an `InsetDrawable` that insets the ripple back to the icon, or takes a `TouchDelegate` on the parent.

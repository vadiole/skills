---
name: vadiole-loading-states
description: Use when a tab switch, navigation, button or list waits on data and the question is whether to show a loading state and for how long, or when a skeleton or spinner flashes or feels slow. Not for empty or error states.
metadata:
  author: vadiole
  version: 1.0.0
---

The idea is to maintain the flow by accounting for the quirks of human perception.

# High-quality pacing for loading states

When an action needs data before it can show its result, decide before the wait starts which case you are in:

1. The data will likely be there before the user perceives a wait. A response within about 100 ms still feels instant. Keep the current screen and show the new state once the data lands, with no loading state in between. If the 100 ms pass anyway, continue as case 2.
2. The data will likely not be there in time, or you know in advance that it can't be. For example, there is no cache and the data must be fetched from the network or generated. Show the loading state at once, and keep it for at least 300 ms after it appears, even if the data lands sooner. Anything shorter reads as a flicker.

"Likely" is about real users on their devices and connections. A read from memory or a small local store is fast for everyone. A network request is very likely to take more than 100 ms.

When you can't tell which case applies, say so and offer to measure it, or let the user pick.

## What breaks the flow

- A half-changed state -> During a sub-100 ms wait the whole old state should stay, and only the press feedback starts on touch.
- Hiding what's already known -> Show the data the previous screen already has at once, and skeleton only the missing part.
- Pacing the request -> The request should run at full speed; delays are only visual tricks.
- A washed-out handoff -> Content should render fully underneath and only the skeleton fades out, e.g. linear, 120 ms.
- A shifting handoff -> The skeleton should match the most probable content and occupy the content's exact box, so nothing moves when content lands.
- A foreign indicator -> The project should have central skeleton, spinner and transition implementations. If it has none, confirm before defining one.
- Going back to the loading state -> A refresh of the same content already on screen should update it in place; a loading state is only for new or unknown content.
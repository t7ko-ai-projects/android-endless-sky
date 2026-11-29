# HUD: jumps left on the route

## User-facing behaviour

In flight, while a route is plotted, a line just under the navigation panel (top left, under
the next system's name) says how many jumps are left: `3 jumps left`, `1 jump left`. It goes
away when there is no route.

## Requirements

- The count is the number of systems left in the travel plan, so it drops by one after each
  jump.

## Decisions

- **Fork-only.** Code: one string set in `Engine` (`t7 jumps left`) and one string element
  in the `hud` interface of `data/_ui/interfaces.txt`.

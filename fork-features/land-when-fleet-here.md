# Land once the fleet is here

## User-facing behaviour

- A **tap** on the navigation panel at the top left ("Can land on: …") lands, as before.
- A **long press** (half a second) arms "land when the fleet is here": the flagship flies to
  the planet at once and hovers over it, and under the navigation panel
  `Waiting for fleet: 3/5` counts the escorts in the system. When all of them are here, it
  lands. This also works while it is already flying in to land; only once the landing
  itself has begun is it too late.
- The landing target is the one shown on the panel; with none, the nearest planet you can
  land on, as the Land command picks.
- A tap on the panel while waiting cancels the wait. So does anything that calls off the
  landing (steering, another autopilot command), leaving the system, or losing the target.

## Requirements

- Escorts that count: not parked, destroyed or disabled, and not stowed in a carrier. A
  disabled escort elsewhere would never arrive, so it is not waited for.
- While waiting the line replaces "jumps left".

## Decisions

- **Fork-only.** Code: `MainPanel` (tap versus long press, `StartWaitingForFleet`,
  `StepWaitingForFleet`), `Engine::SetNavigationNote` (the HUD line), and
  `data/_ui/interfaces.txt`, where the land button over the navigation panel becomes a box
  so that `MainPanel` can tell a tap from a long press (a button fires on touch down).
- The hold uses the landing autopilot's own `WAIT` (the same one that holds a fleet jump),
  set through `AI::SetHoldLanding`, so the ship approaches and hovers as usual.

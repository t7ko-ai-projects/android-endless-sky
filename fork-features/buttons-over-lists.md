# Buttons work over scrolling lists

## User-facing behaviour

- A button drawn over a scrolling list (e.g. the fleet screen's buttons over the ship's
  stats, outfits or cargo) works when tapped; before, the list took the tap.

## Decisions

- **Fork-only, a general fix.** `Panel::DoFingerDown` and `DoFingerUp` check a panel's own
  buttons (zones) before its child panels, since the buttons are drawn on top of them.

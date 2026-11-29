# Shipyard: a separate warning before selling the flagship

## User-facing behaviour

When the ships to sell (or sell as hulls) include your flagship, a red full-screen warning
comes first: "You are about to sell your FLAGSHIP", with the ship's name, and two buttons,
**Keep it** and **Sell flagship**. Only **Sell flagship** goes on to the usual sale dialog,
where the sale still has to be confirmed. Anything else (Back, Escape, Enter, a tap
elsewhere) cancels.

## Requirements

- No change when the flagship is not among the ships being sold.
- Enter does not confirm, so a key press meant for the usual dialog cannot sell the
  flagship by accident.

## Decisions

- **Fork-only.** Code: `ShipyardPanel::Sell`, which shows the warning, and
  `SellAfterFlagshipWarning`, the upstream sale code; the warning panel is a small class in
  `ShipyardPanel.cpp`.
- Red, full screen and unlike the game's usual dialogs, so it catches the eye.

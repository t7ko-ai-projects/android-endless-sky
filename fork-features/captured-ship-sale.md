# Bulk sale of captured ships

## User-facing behaviour

- Every ship you capture by boarding is tagged **captured**. The tag is saved with the game
  and stays until the ship is sold or you choose to keep it.
- **Shipyard:** a new row of buttons. **Select captured** (key `c`) selects every tagged ship
  at this planet (never the flagship); from there use the usual Sell or Sell Hull, and
  deselect any you want to keep first. **Keep** (key `e`) removes the tag from the selected
  ships.
- **Fleet list** (Info → player tab): tagged ships have a `*` before their name; **Keep**
  appears when a tagged ship is selected, also in flight. The player panel shows
  "captured to sell: N".
- **Marks:** in the shipyard and outfitter sidebars, a tagged ship has a yellow square in its
  top-right corner.
- **Reminder:** landed on a planet with a shipyard, "N captured ships to sell" shows in
  yellow at the top right of the landing screen.

## Requirements

- Ships stay in the fleet as usual between capture and sale; nothing is parked.
- Tags are stored in the save as `t7 captured ship <uuid>` lines; upstream ignores them.
  A tag whose ship has left the fleet is dropped at the next save.
- A tagged ship that becomes your flagship keeps its tag but is never selected by Select
  captured.

## Decisions

- **Fork-only.** Code: `PlayerInfo` (tags, save and load, set on `CaptureShip`),
  `ShipyardPanel` (third button row), `ShopPanel` (sidebar mark), `PlayerInfoPanel` (mark,
  Keep, count), `PlanetPanel` (reminder), compact `interfaces.txt` (Keep button).
- Keyed by ship UUID, which the game keeps across saves.

# Smoke test

A quick manual check on a new build after rebasing the fork onto an upstream release.
Each fork feature gets one step: one action and one thing to look at.

1. **Jettison button** ([spec](jettison-button.md)). With Nerve Gas installed, take off,
   open Ship Info and tap the Nerve Gas row: the bottom button reads **Jettison** and is
   enabled. Tap empty space: it reads **Dump Cargo** (enabled if there is cargo).
2. **Own app ID** ([spec](app-id.md)). The launcher shows **Endless Sky (t7)**; if
   endless-mobile is installed too, both icons are there and each opens its own saves.
3. **Ship Info scrolling** ([spec](info-panel-scrolling.md)). On a ship with many
   outfits, open Ship Info and drag up inside the outfits box: the list scrolls and its
   last outfits come into view. Drag inside the stats box: it scrolls too.
4. **Nerve Gas on capture and pickup** ([spec](nerve-gas-auto-drop.md)). Capture a ship that
   carries Nerve Gas: the boarding messages say it was jettisoned and the new ship has none.
   Fly over the dropped boxes: your ships don't collect them.
5. **Escort counts** ([spec](escort-counts.md)). Info → player tab shows "active escorts".
   In flight, `N/M` is above the escort icons; let an escort's shields drop to 30% (yellow
   light) or get it disabled (red light). After `N/M`, `S x% H y%` drops as escorts take damage, and turns bold yellow
   when an escort runs low on energy or hot.
6. **Shop scrollbars** ([spec](shop-scrollbar.md)). In the outfitter, drag the scrollbars
   with a finger: they are thicker and easy to grab.
7. **Full table in Ship Info** ([spec](ship-info-full-table.md)). Info → ship tab: the
   energy/heat table has thrusting, turning and net-change rows, like the outfitter.
8. **Save button** ([spec](save-button.md)). Land, buy something, tap **Save**: "Game
   saved." Quit to the main menu and load the main save: the purchase is there.
9. **Background save** ([spec](background-save.md)). Land, buy something, switch to another
   app, then force-stop Endless Sky (t7) in Android settings. Start it and load: the
   purchase is there.
10. **Map memory and notes** ([spec](map-memory-and-notes.md)). After visiting the Ember
   Waste, open the map far away: those systems are squares with names. Select one, tap
   **Note**, write "jump test"; tap **Search**, type "jump": it is circled in yellow.
11. **Fleet list tools** ([spec](fleet-list-tools.md)). With a long fleet, drag the bar on
   the right of Info → player tab: the list follows. Select a ship, tap **To Bottom**, then
   **To Top**: it ends up last, then just below the flagship.
12. **Outfit count ticks** ([spec](outfit-count-ticks.md)). In the outfitter, select an outfit
   with one ship selected: ships with 1-3 show that many ticks, more than 3 show one tick
   and a count; ammo in the thousands shows like `x2.8k`. Unselected ships' marks are dim.
13. **Landable dot** ([spec](landable-dot.md)). On the map, a visited uninhabited system with
   a planet shows a pale green dot; one with no planet doesn't. Switch to the Stars view: the
   dot moves to the lower right of the stars.
14. **Fleet toggles** ([spec](fleet-toggle-display.md)). With escorts, open the fleet command
   menu and pick Gather. Open it again: Gather has a bright ring and reads "(on)". Pick it
   again and reopen: the ring is gone. With a cloaking device, turn it on: its icon is red.
15. **Target picker** ([spec](target-picker.md)). In a busy system, tap the target display:
   the next ship is targeted. Hold it: a grid of hostile ships with distances opens; turn on
   My fleet and Friendly and more appear. Tap one: it becomes the target. Reopen and hold a
   disabled ship: your flagship goes to board it. Tap a card's top-right cross: it goes;
   top-left cross: all of that model go; turn on Hidden: they come back, dimmed. Disable an
   enemy: a gray light blinks top left of the target display; tap it and you board it. On
   the boarding screen, tap Done and hide: the light goes out and the ship is gone from the grid.
   With escorts, disable two ships of one model, open the grid and tap **Destroy disabled**
   on one: your escorts destroy both. Tap **Attack** on another: they attack it.
16. **Build note** ([spec](build-note.md)). On the main menu, above the version, a short
   description of the build and its date.
17. **Double-tap to land** ([spec](map-double-tap-land.md)). In flight, open the map and
   double-tap a planet card of this system: the map closes and your ship lands there.
18. **Flagship sale warning** ([spec](flagship-sale-warning.md)). In a shipyard, select your
   flagship and tap Sell: a red warning appears first; Keep it cancels, Sell flagship goes
   on to the usual dialog. Selling another ship shows only the usual dialog.
19. **Captured ships** ([spec](captured-ship-sale.md)). Capture two ships: they get a `*` in
   the fleet list and "captured to sell: 2" shows. Select one, tap Keep: its `*` goes. Land at
   a shipyard: the reminder shows; tap Select captured: the other one is selected; Sell it.
20. **Jumps left** ([spec](jumps-left.md)). Plot a route three jumps long and take off:
   "3 jumps left" shows under the navigation panel; after a jump it reads 2.
21. **Land when the fleet is here** ([spec](land-when-fleet-here.md)). Jump ahead of your
   escorts, then hold the navigation panel: "Waiting for fleet: 1/3" shows and your ship
   flies to the planet and hovers there; when the last escort arrives, it lands. Also try the
   long press while it is already flying in to land. Tap instead: it lands at once.

## Adding a feature

The commit that adds a feature adds its step here, in the order features were added.

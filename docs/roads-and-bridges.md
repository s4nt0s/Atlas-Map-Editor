# Roads, bridges, and tunnels

[All guides](README.md) · [Find a command](commands.md) · [Map terms](terms.md)

- [Lay a road](#lay-a-road)
- [Build or change a bridge](#build-or-change-a-bridge)
- [Take down an overpass](#take-down-an-overpass)
- [Does the bridge actually cross the water?](#does-the-bridge-actually-cross-the-water)
- [Test a failure before it happens](#test-a-failure-before-it-happens)
- [Closed arches and working tunnels](#closed-arches-and-working-tunnels)

A working crossing needs a continuous deck, usable approaches and a way out at either end. Follow the route past the end of the pavement.

## Lay a road

Press <kbd>D</kbd> → **Road**. Pick the supported road surface. Drag between two points with **Straight & bend**. Change direction with <kbd>R</kbd>. For several corners, use **Follow stroke**. Draw the route, pause to inspect the preview and return to the first point for a loop.

![Millbrook’s roads meet at paved intersections around a park. The Road tool is set to paved roads.](images/roads.webp)

Follow the lane markings around the square in Millbrook. A clean junction carries the full road width through the turn. Check the corners near buildings before committing a long stroke.

Follow stroke can move an endpoint by up to two cells. Increase the detour limit if a building blocks the route. For a hill, drag along a grid axis over a wide ramp. **Cut ramps** needs a straight approach of at least three cells on each side. In New Urban, use dirt tracks for Y slopes.

## Build or change a bridge

| Roads control | What to check |
| --- | --- |
| Bridge → Low | Point at straight water with three parallel lanes. **Snap** searches up to four cells to either side. Use <kbd>R</kbd> to change direction. Click when both ends meet the banks. |
| Approaches | Choose a length for the matching road on both sides. Check each copy when symmetry is on. Include **Repair huts** only where there is room at each end. |
| Bridge → Elevated | Drag 5–51 cells between clear banks to create raised approaches, or click between matching, straight four-level cliffs. Inspect the lanes alongside the center and the route below. |
| Gap, Resurface, Restore | Use Gap on a low crossing to begin with a break. Resurface changes the deck and keeps an existing gap. Restore repairs the deck. Check the result in Balance. |
| Remove | Choose **Roads → Remove**. Click a low deck to lift the span. Use **Erase → Terrain pieces** separately on leftover roads. Use **Water → Drain** for dry land. |

![Blue Allied tanks and IFVs on the paved deck of the Cedar Reach bridge, with a repair hut on each bank.](images/convoy.webp)

The Allied vehicles were placed along the center of this bridge to show its scale. Check the road joins beside the repair huts, then test the crossing with moving units in the game.

## Take down an overpass

Press <kbd>D</kbd> → **Remove**. Look for the **Elevated bridge** menu. The deck has a center and two side lanes. Erase protects the entire crossing, even where you can see the ground beneath it.

| Elevated bridge setting | What changes |
| --- | --- |
| Deck only | Click the span to keep the approaches. With Auto-apply on the deck goes immediately. Use Bridge → Elevated between the remaining ends to rebuild it. |
| Restore cliffs | Click the span or either bridgehead. Preview the wall closing across each opening. Keep the high ground, ramps and roads. Press <kbd>Esc</kbd> to try another option. |
| Lower approaches | On a standard pair of raised approaches, remove the bridge, both ramps and their roads. If the slopes have changed or the bridge connected existing hills, choose Restore cliffs instead. |

For the last two choices, check **Remove matching repair huts** only when you want Atlas to remove neutral huts at the ends too. Move owned or linked huts yourself. Clear any locks, occupied tiles or waypoints before trying again. Each preview covers one crossing, even with symmetry on.

> [!TIP]
> **Already took the deck off?**
>
> Choose **Restore cliffs** or **Lower approaches** and click a remaining bridgehead. Atlas looks for a matching pair, including on a reopened map.

## Does the bridge actually cross the water?

A complete bridge can lead back to the same bank. Even if the two starts connect by a long detour, the bridge may do little to shorten the trip.

![Two decks on one bank fail to cross the lake. Bridges on opposite flanks connect both starts even if one bridge is closed.](images/bridge-routes.jpg)

The blue and orange dots are the starts. The first pair of decks crosses two small bays. Moving them to the narrow water on each flank gives each player a route across the lake. Close one span at a time to check the remaining route.

1. Press <kbd>F8</kbd>. **Blocked bridge approaches** means an end has no straight exit. **Bridges near the same bank** is a design note. Both ends are near the same player and there is a short walk around. Keep a deliberate shortcut if it suits your map.
2. In **Split**, compare the gold original decks with the green replacements. Check the estimated trip between starts. Use **This site** for one bridge or **All sites** for the group. If an existing pair is mirrored, Atlas looks for two matching sites.
3. Choose **Preview fix** and inspect both ends. Press <kbd>Enter</kbd> to apply or <kbd>Esc</kbd> to cancel. <kbd>Ctrl+Z</kbd> restores the previous locations together.

This repair moves complete low bridge overlays. It leaves the terrain, objects and linked decks in place. Check for gates, walls and side exits before moving a bridge. If you see no safe replacement, check for locks, roads, huts, deposits or a waypoint or cell tag on the landing. Try **Plan crossings** to choose your own site. Review incomplete spans in Roads. Use **Restore** for a deliberate gap you want to close.

> [!TIP]
> **On a new map**
>
> Atlas favors shortcuts across a channel, keeps three lanes clear for two rows beyond each end and checks the final route after placing scenery. With all bridges closed, each start must still have a land route to the other starts, deposits and tech buildings. If fewer bridges fit, narrow the water or move a crossing pin. Test low bridges on naval maps as well. They can split a water route.

## Test a failure before it happens

In **Balance → Test bridges**, close a span in the simulation. Compare the dashed original path with the solid detour. Look for lost build space or resource access. Reset returns to the actual map’s bridge state. To change the real deck, go back to Design.

## Closed arches and working tunnels

**Roads → Tunnel** places a closed decorative entrance on a suitable foreground cliff. **Remove** restores the cliff and removes matching signs. Check the approach road separately.

For a passage, open **Tunnel passages** with <kbd>Ctrl+Alt+K</kbd>. Raise a ridge or select the top of an existing straight four-level ridge. Choose direction and width. Compare the ground detour and proposed underground route. Inspect the lane list for routes that stop short.

> [!WARNING]
> **Test both directions in the target game.** Underground travel is experimental. An arch by itself does not create a route. A line drawn in the editor cannot establish that vehicles will enter and leave correctly.

---

[All guides](README.md) · [Player starts and ore fields](player-starts.md) · [Atlas home](../README.md)

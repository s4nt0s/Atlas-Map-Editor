# Rivers, lakes, and waterfalls

[All guides](README.md) · [Find a command](commands.md) · [Map terms](terms.md)

- [Water, drainage and islands](#water-drainage-and-islands)
- [Make a double-cliff waterfall](#make-a-double-cliff-waterfall)
- [Return a whole lake or river to land](#return-a-whole-lake-or-river-to-land)
- [Shape a winding path with F2](#shape-a-winding-path-with-f2)
- [Plan bridges before committing the river](#plan-bridges-before-committing-the-river)

Plan the banks before you plant trees. Leave a straight stretch with clear land on both sides wherever you want a bridge.

## Water, drainage and islands

| Control | When to use it |
| --- | --- |
| Add water | Press <kbd>W</kbd>. Start on open, level ground with a 9- or 11-cell brush. <kbd>Shift</kbd> draws a straight channel. **Continue past map edges** carries the channel beyond the playable boundary. The optional bank paint is lawn in Urban, icy ground in Snow and sand in the other theaters with water. |
| Drain | Paint water back into land. Start with a wider brush where two banks nearly touch. If a bridge is in the way, remove its complete span first. To drain a channel that crosses the map edge, take the brush all the way to that edge. To make a low island with beach access, drain the center of a lake. |
| Island | In deep water, **Raise** makes a clifftop. Leave at least two clear cells before the beach. **Trim** cuts the high edge. **Sink** takes out an empty island. Extend the lake with Add water. |
| Falls | Use [Double](waterfalls.md#make-a-double-cliff-waterfall) to fit two connected waterfalls. Drag downhill to raise new cliffs, or click a straight four-level lip. **Remove** closes the cliff faces and keeps the outer pools. |

Shorelines consist of multi-cell pieces. Atlas may round a tight bend to make them join. A one-cell sliver, a locked corner or a change in elevation can prevent a fit. Widen the bend or move it a few cells and compare the result. For many shapes you can hold <kbd>Ctrl</kbd> on release to choose **Protect player starts** in the preview.

## Make a double-cliff waterfall

A double waterfall uses two four-level cliffs. With the bottom pool at level 0, the water starts at 8, crosses a shelf at 4 and ends at 0. Atlas fits the rock faces, the water between them and the banks in a single edit.

![A high pool on Atlas Wide Falls spills onto an intermediate shelf and a lower pool. The Inspector shows two steps.](images/falls.webp)

On Atlas Wide Falls, start at the top right and follow the water down to the left. The short pool between the two rock faces is the middle shelf. Choose Find waterfalls to inspect an existing chain.

1. For a first attempt, press <kbd>Shift+F1</kbd>, choose **Twin Falls** and select **Start lesson**. You get a separate Temperate map with two player starts. To follow along on your own map, press <kbd>Ctrl+K</kbd> and search for **Double-cliff waterfall**. You can also press <kbd>W</kbd> and choose **Falls → Build → Double**.
2. On level ground, leave **Raise missing cliffs** on. Start where you want the first drop. Drag downstream to set the direction and release to preview. A click uses the highlighted flow arrow. In the lesson, drag from A to B. The lengths of the pools come from the sliders.
3. Use the square **Fit waterfall in view** button to see the full outline. Check your starts and the space behind the upper pool. The blue diagram shows the water levels. A gold line shows the optional path for ground units. Use **Before** and **After** to check the rest of the map.
4. Set **Spacing** to **0** for the closest fit. Each stock piece includes some water, so you’ll still see a small pool on a front-facing shelf. Increase Spacing to add a channel. Drag **Falls width** to change the entire face. Use **Upper pool** and **Lower pool** for the ends.
5. Use **Move** to step one cell at a time. **Find a spot** searches near a missed click or the center of the view. **Find another spot** offers a fresh placement. These searches keep away from player starts. If an adjustment fails, Atlas gives a reason and keeps the last working preview.
6. Press <kbd>Enter</kbd> to keep the preview or <kbd>Esc</kbd> to leave the map unchanged. New cliffs and stacks always stop for this review. A single cut into an existing wall can apply directly on release. Hold <kbd>Ctrl</kbd> on release to review it.

### Compare the drops

![Two drops of four levels with no channel](images/falls-pair.jpg)

**Double • Spacing 0.** The two stock faces meet. There is no extra channel between them.

![Two drops of four levels with a five-cell pool](images/falls-channel.jpg)

**Double • Spacing 5.** The middle pool is on level 4. Drag Spacing to give the water more room on that shelf.

![Three drops of four levels from height twelve to zero](images/falls-triple.jpg)

**Triple • Spacing 3.** This profile needs twelve free levels above the base. A base of 3 would put the top above the height limit of 14.

### Inspect the spray or move a drop

In **Game art → After**, choose **Close-up** below the diagram. Use the left and right arrows below the picture to inspect one face at a time. Play or pause the water where the game provides moving artwork. **Reduce motion** starts it paused. Choose **Levels** to see the diagram again.

To move the preview with the mouse, choose **Drag on map**. Drag the gold middle to move a new hill, or slide along an existing ledge. Pull one mint arrow to change the width while the other bank stays put. Watch the width and coordinates above the top drop. <kbd>Esc</kbd> during a drag takes back just that pull. Release the mouse to keep adjusting the preview. You can also focus a handle with <kbd>Tab</kbd>, use the arrow keys, then press <kbd>Enter</kbd> to return to the map.

If you’ve just applied the falls, choose **Adjust waterfall** along the bottom or press <kbd>Ctrl+Shift+J</kbd>. Change the width, pools, direction, position or drop count where the terrain allows. Atlas recalculates the whole feature from the original ground. One <kbd>Ctrl+Z</kbd> returns to the previous version. Adjustment is available while that build is the latest edit in its open tab. Saving the project won’t preserve the adjustment controls across sessions.

### Learn from a waterfall in another map

1. Open a map with <kbd>Ctrl+O</kbd>. Press <kbd>Ctrl+K</kbd> and search for **Find waterfalls**. You can also select the rock face with **Inspect**. An intact waterfall shows its width, direction, levels and spacing. A pair counts as one site if both complete faces align, have the same width and share a continuous channel.
2. Choose a height change such as **8 → 4** to center that face. **Next site** visits a different waterfall when there are several. With just one site, **Fit view** shows the whole set.
3. Choose **Use as brush** or <kbd>Alt</kbd>-click the rock face. On a read-only map, choose **Sample waterfall**. You can sample a [FinalAlert 2 map](troubleshooting.md#finalalert-2-map-opens-read-only) while leaving its file untouched.
4. Switch to your destination tab. Press <kbd>W</kbd>, then **Falls → Build → Use sample**. The sample remembers the number of drops, width, direction and gaps. The destination supplies its own artwork, pools and ramp settings. An arrow shows any turn needed for that theater. Your selection clipboard stays separate. The sample stays available until you forget it, replace it or close the last tab. Save a favorite brush in **Quick tools** for another session.
5. Click clear ground with the chosen arrow or drag downhill to set a new direction. Choose **Find a spot** for a nearby suggestion. Review the result, then press <kbd>Enter</kbd>. <kbd>Ctrl+Z</kbd> undoes the entire placement.

With **Triple**, check **Separate spacing** to give the two channels different lengths. For example, set **Upper gap** to 0 and **Lower gap** to 7. Uncheck it to use the upper value for both gaps. Existing ledges keep their positions. Press **Fit waterfall in view** to keep the outline visible while adjusting the preview. Pan or zoom to take over the view.

The brush supports up to three linked drops, widths from 4 to 12 cells, and 0 to 18 extra cells per channel. New Urban uses even widths for ↙ because its middle pieces are two cells wide. An odd sample or drag in this direction fits one cell narrower. Check the width in the preview. A missing end piece prevents sampling. If another editor split the water or used different widths, inspect the faces separately.

On Snow, check the [light at the top](lighting-and-sound.md#inspect-a-cliff-or-a-snowy-summit) if the ground looks pure white.

### Resize a waterfall after reopening a map

Use **Inspect** to click a waterfall and choose **Resize here**. Or press <kbd>Ctrl+K</kbd> and search for **Resize waterfall**. If the file is read-only, [edit a copy](troubleshooting.md#finalalert-2-map-opens-read-only) first.

1. Look for two mint arrows on the top drop. Pull one end to widen or narrow the falls from that bank. The opposite bank stays put. Drag the gold middle to slide the opening along the cliff. All linked faces move together. Heights, spacing and ramps stay in place.
2. To let Atlas choose which bank to move, use **Falls width**. It tries the center you chose first. If the opening can only fit off center, look for an arrow and the number of cells it shifted. Move the slider back to try the original center again.
3. Click the **Shift** arrows to slide the opening one cell along the ledge. You can shift up to four cells if the new channel still overlaps the old one. Click the position between the arrows to center it again.
4. Blue marks land that will rise to fit a corner. Gold marks water that will become land. Turn off **Fit cliff corners** before widening to keep the original cliff outline. If a size does not fit, Atlas keeps the last successful preview. Try a smaller change or **Reset opening**.
5. Choose **Drag on map** to hide or show the handles. Compare **Before** and **After**. Look at the water leading to the falls and the route around the hill. Use **Close-up** to see each face. Press <kbd>Enter</kbd> once to keep the change or <kbd>Esc</kbd> to cancel. <kbd>Ctrl+Z</kbd> restores the previous version.

**Resize blocked** means a cell on the rock face needs to stay as it is. Choose **Show on map** to center it. Use **Next blocker** if several cells are affected. Pay special attention to a mission waypoint, cell tag or bridge. To leave it alone, choose **Use as brush** and build on another ledge.

**One end won’t move?** Pull the other bank or try the slider. When Atlas cannot complete the change, it shows the reason and keeps the last working preview. During a drag, press <kbd>Esc</kbd> to restore just the last position. Once you release the mouse, <kbd>Esc</kbd> cancels the whole preview.

Both pools need a full row of water at the opening. A bridge, object, waypoint, lock or missing piece can prevent a fit. Leave it in place and try **Use as brush** on open ground if you want to keep the original. To change the number of drops or rebuild the whole hill, use **Adjust waterfall** while the original construction is the latest edit in this tab.

### Fit a hand-built cliff

To let Atlas pick, choose the number of drops, leave **Ramps to the top** off and press **Fit to cliffs**. Atlas searches the map for straight ledges at the right heights. It keeps the terrain heights and avoids player starts. Try this on an existing hill before building a new one.

Look below the diagram for **Fit to cliffs**. **Upper 7 → 5** means the upper pool needs to be two cells shorter here. **Straight pools** keeps the banks close to the water. The preview can also narrow the opening. Use **Previous ledge** or **Next ledge** where available. Applying a suggested fit leaves your normal brush sizes in place. If Atlas can’t find a site, try fewer drops or click a clear ledge yourself.

Click a straight four-level lip with level ground above and below it. Leave a cliff cell clear on both sides. If you’ve already built two aligned ledges, click either one. Atlas follows their direction and spacing. To keep the existing elevations, switch off **Raise missing cliffs**. If that switch is on, Atlas can add a higher terrace above a single ledge when there’s enough flat ground.

| If you want to… | Try this |
| --- | --- |
| Give vehicles a way up | On level ground, enable **Ramps to the top** before building. Leave space behind the upper pool. Each nine-cell opening includes a three-cell path. The gold guide is only visible in the editor. For existing hills use [Connect cliff levels](cliffs-and-ramps.md#connect-cliff-levels). |
| Build on a crowded map | Try a width of 4 and pool lengths of 3. Turn off **Widen pools**. Keep objects, resources, ice, roads, waypoints and bridges clear. Check active selection limits and Terrain locks. A triple needs 12 levels of headroom. The highest level is 14. |
| Flow the other way | Temperate and Snow have all four directions. The stock Urban set offers ↘, ↙ and ↗. New Urban offers ↘ and ↙. Desert and Lunar lack a complete set. Atlas checks the connected artwork before offering a direction. |
| Take out a waterfall | Choose **Water → Falls → Remove** and click the face. Leave **Remove linked drops together** on to close up to three matching faces along one channel. Turn it off to close one. The outer pools, cliffs and access ramps remain. A short isolated channel can fill in if the closing banks would overlap. |

### Restore one cliff or the whole chain

Use **Water → Falls → Remove**. Aim at a waterfall’s rock face. With the brush cursor on, the red outlines show the pieces you’re targeting. Pause there for a preview of the restored banks. Leave **Remove linked drops together** on for aligned faces of the same width with continuous water between them. Switch it off to close a single drop. Hold <kbd>Ctrl</kbd> on release to review even a single cut.

Compare **Before** and **After**. The ramps stay in place. The pools can change shape to make room for banks. Atlas fills an isolated channel if it’s too short for two banks. To drain a remaining pool, use **Erase → Whole lake or river** and review everything it touches. To reverse a hill you just built with the falls, use <kbd>Ctrl+Z</kbd> right after building.

### I erased the pool. Why is a strip of water still there?

The last row feeds the waterfall. An ordinary eraser protects the rock and the water it needs. To finish the job, select **Water → Falls → Remove** and click the rock. If a channel has dried up between two falls, close the separated faces one at a time.

**Gold** marks water that will become dry land. This can happen at a short channel, at an almost empty pool or where a cliff faces away from you. Compare **Before** and **After**. If a lock or object blocks the repair, check the reported cell first. If the banks need more space, widen the pool with **Add water** and try again.

When a thin border surrounds a dry pool, try **Clear dry bank paint**. It starts off because a border can include paint you added yourself. Atlas skips borders near surviving water on the same level and avoids protected cells. Check the new surface in **After**. Press <kbd>Enter</kbd> to keep everything in one edit, <kbd>Esc</kbd> to cancel or <kbd>Ctrl+Z</kbd> to undo.

> [!TIP]
> **Finish Twin Falls**
>
> To follow the pictures, keep the original two drops and ramp settings. Use **Next step**. Drag from inside the lower pool to B, then click the ring across the river to fit a stone bridge. Choose **Show me** to preview a suggested stroke. Open <kbd>Ctrl+F8</kbd> to check the result.

### What if I turn the waterfall?

Try changing **Flow**, **Spacing** or **Lower pool** before you apply the first step. The next rings follow your lower pool. Atlas can turn the outlet to avoid trees, narrow the line brush and rotate the bridge. A long pool may already reach a clear crossing. Follow the current rings even if your map looks different from the example.

A separate pond or bridge won’t finish the exercise. Join the lower pool to B and keep both banks of the crossing clear. If you chose Single, or there’s no space for the outlet, use **Adjust waterfall** while it’s your latest edit. Choose Double, reduce spacing or turn the flow, then press <kbd>Enter</kbd>. You can also start a new practice copy in Map school.

## Return a whole lake or river to land

1. Press <kbd>E</kbd> and choose **Whole lake or river**. You can also reach it from **Water → Drain**. Click the water or one of the shore pieces. The preview follows connected water through channels at the same elevation. This works on one body of water at a time.
2. Check the full extent with **Before** and **After**. A narrow channel might connect a small inlet to a much larger sea. If the outline reaches too far, cancel and use a smaller Drain brush.
3. The strip of ground texture beside the old shore stays by default. Where available, try **Clear bank paint** to remove matching paint within three cells. This can include your own sand, lawn or icy textures. Toggle it off to keep the strip.
4. Use <kbd>Enter</kbd> to apply or <kbd>Esc</kbd> to cancel. <kbd>Ctrl+Z</kbd> restores both the water and any paint you cleared.

> [!WARNING]
> **Atlas left the river in place?**
>
> Check the far bank and any selection limit. Remove bridges with <kbd>D</kbd> → **Remove**. Close waterfalls, sink raised islands and move boats or markers before draining a whole body of water. For a local change, use **Water → Drain**.

## Shape a winding path with F2

1. Start in Water and press <kbd>F2</kbd>. Choose **Curve** for a flowing channel or **Lines** for straight sections. Add a point at each bend. Try **Oval** or **Box** for closed shapes.
2. Drag a point to move it, click a segment to add one and right-click a point to remove it. While drawing, <kbd>Ctrl+Z</kbd> undoes a point edit. Select a bend and pull the double arrow to change its width. Double-click the handle to reset it.
3. Use **Path options** to adjust rounding and taper. Choose a stroke, ring or fill when offered. **Save path** keeps the points and widths with your project. Use <kbd>Ctrl+K</kbd> and `@` followed by its name to reuse it later.
4. Press <kbd>Enter</kbd> to preview. Press <kbd>Esc</kbd> to return to the points or <kbd>Enter</kbd> again to apply. For a river, consider **Plan crossings** before accepting.

> [!TIP]
> **Reuse the same drawing**
>
> Try <kbd>F2</kbd> from Inspect for a selection. With roads, walls and object rows, use Trace. For keyboard control, aim with the arrows, add points with Space and move a selected point with Alt and the arrows.

## Plan bridges before committing the river

Choose **Plan crossings** in Water or its preview. The planner looks for three level lanes away from the starting plots. Drag a numbered site to a blue dot, or step through the choices and use **Add site**. Pick approaches and repair huts. Try **Race to bridge** to compare the two starting routes to its center.

---

[All guides](README.md) · [Roads, bridges, and tunnels](roads-and-bridges.md) · [Atlas home](../README.md)

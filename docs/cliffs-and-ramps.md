# Shape rolling ground, cliffs and ramps

[All guides](README.md) · [Find a command](commands.md) · [Map terms](terms.md)

- [Add rolling ground without cliffs](#add-rolling-ground-without-cliffs)
- [Raise, extend or lower](#raise-extend-or-lower)
- [Close a flank with a cliff](#close-a-flank-with-a-cliff)
- [On a brand-new hill](#on-a-brand-new-hill)
- [On an existing cliff](#on-an-existing-cliff)
- [Connect cliff levels](#connect-cliff-levels)

A conventional cliff changes height by four levels. A ramp lets ground units cross that drop. A gentle grade is useful for smaller changes.

## Add rolling ground without cliffs

Leave **Rolling ground** off while you lay out a town, a starting base or a long road. Place important objects first. To reserve land for later, press <kbd>S</kbd> and drag a selection across the future building site. Include room for entrances and expansion.

![Rise or Dip follows a stroke. Scatter hills spreads several low summits. Outside selection leaves a protected building site flat.](images/rolling-ground.jpg)

A narrow stroke follows your hand. A broad stroke gives Atlas room to space several hills. In the last example, the blue diamond stays exactly as you left it.

1. Press <kbd>H</kbd>. Under **Rolling ground**, choose **Rise** to draw a low ridge. Try a 9-cell brush across open ground. **Dip** cuts a shallow hollow on flat ground above level 0. Each stroke changes the ground by one level and shapes the sloping sides.
2. Choose **Scatter hills** for a wider patch. A 25-cell brush is a good start. Choose **Sparse** for occasional rises, **Subtle** for gentle variation, or **Rolling** and **Rugged** for more hills. Increasing **Amount** keeps the first hills at the same seed and size. Each crest stays one level high. **Hill size** changes how broad the shapes are. Leave **Protect play areas** on to keep room around starts, mines, resources and key routes.
3. Drag to paint. Hold <kbd>Ctrl</kbd> as you release to review a stroke. For a larger pass, use **Preview whole map**, or with a selection, choose **Preview in selection** or **Preview outside selection**. Turn off **Constrain tools to selection** in Select to work outside it.
4. In an area preview, compare Before and After. The percentage counts new slope tiles in the chosen area. A busy map may leave less room for slopes. Try **Reroll hills only** or change the amount and size. Each preview starts from your original ground. Press <kbd>Enter</kbd> to apply, <kbd>Esc</kbd> to cancel or <kbd>Ctrl+Z</kbd> to undo the full pass after applying.

**No change?** A slope needs flat, empty ground for its center and edges. Try a wider patch away from existing slopes and roads. Atlas skips locked cells, objects and resources even with play area protection off. Turn on **Elevation view** to inspect heights. Gentle slopes can reduce building space. Check both bases in Balance, run <kbd>F8</kbd> and playtest the map.

## Raise, extend or lower

1. Press <kbd>H</kbd> → **Raise**. Leave **Detect base height** on. Start on open, level ground and drag. Leave room for the wall, especially near protected areas.
2. Start the next stroke on the edge to extend the same terrace. Painting farther inland can add a higher tier. Use **Lower** to cut into an edge. For a complete removal, use [Erase → Whole hill](cliff-gaps.md).
3. For small changes use the gentle slope arrows to raise or lower one step, **Level** to aim at one height and **Smooth** to soften a transition. Check Elevation view. Use **Style** where alternate cliff sets exist.

![Snowy cliffs below a road and buildings on Switchback with Raise selected in the Height tool.](images/cliffs.webp)

On Switchback, the rock face below the bend in the road marks the edge of the upper level. Start on the flat snow beside the road to extend the top. Leave room for a ramp down to the lower ground.

## Close a flank with a cliff

To keep units from slipping between a hill and the map edge, press <kbd>H</kbd>, choose **Raise** and turn on **Continue past map edges**. Try a 13-cell brush. Drag from level ground to the side of the map. Atlas fits the end of the cliff in the hidden border, just as Water does. To leave a route around the end, stop inland.

In a sketch, draw **Hills** to the edge. The generator and Quick Match handle the border automatically. If a ridge cuts off a base or resource, Atlas can leave a pass through the hills. To check a detour, press <kbd>F9</kbd>, choose **Cross section**, mark points on opposite sides of the ridge and select **Ground route**. Check travel between starts in **Balance**.

For a shorter cliff, brush the top with **Lower** or brush the face with **Erase → Terrain pieces**. Both tools follow the end into the border. **Whole hill** previews the entire connected terrace, including hidden cells. If trees or rocks occupy the hill, first clear them with **Erase → Scenery**. A sound may use a numbered waypoint there. To keep the sound, choose **Starts → Waypoints**, enter that number and click a new location. Selection limits, protected cells and obstacles still apply. If a narrow border leaves no room for complete cliff pieces, use **Resize a copy** and add more margin.

## On a brand-new hill

In the preview of a single empty hill choose **Plan ramps**. Click a line or a dot. **Suggest** tries two approaches on different sides. Click a numbered entrance to remove it. On a round hill, **Fit ramp landings** can propose straighter stretches. If the hill extends off the map, Atlas looks for a landing inland and leaves the hidden end in place. Compare added and trimmed cells. **Restore original hill** returns to the initial outline.

**Keep hill only** drops the planned entrances. Press <kbd>Enter</kbd> to apply the proposal as one edit. <kbd>Ctrl+Z</kbd> removes the whole step. If the hill is already on the map, use Ramp directly.

## On an existing cliff

| What you see | How to use it |
| --- | --- |
| Solid guide | A ramp fits at the chosen width. Click to place. For a guaranteed preview, hold <kbd>Ctrl</kbd> on release or use **Preview ramp** in the inspector. |
| Dot | A narrower width fits. Click to check the proposed width, then accept or cancel. |
| No straight opening | With **Show ramp guides** on, move over a curved cliff. Pause to see the proposed shape. Click to review a fitted landing. Check raised and lowered cells before applying. |
| No safe landing | Choose a wider edge. Clear both approaches. Leave space near starts, other ramps and locked cells. Each mirrored copy needs room. Freehand allows one entrance. |

![A solid cyan ramp guide follows a straight section of cliff on Atlas Wide Falls. The Ramp controls are open on the right.](images/ramp.webp)

Choose Ramp and turn on Show ramp guides. The solid line marks a stretch that can take the selected width. Check the landing above the line and the exit below it before placing the ramp.

Use the opening arrows to visit straight sections. To **close** a ramp later, click it once in Ramp mode or with **Erase → Terrain pieces**. The preview restores a wall across the current entrance. It keeps the landing’s shape. To recover the exact curve from before fitting, undo the fitting step or restore a saved version.

## Connect cliff levels

Use this when you have several terraces and want one clear route from the foot to the summit. For a new waterfall on level ground, [Ramps to the top](waterfalls.md#make-a-double-cliff-waterfall) builds access with the cliffs.

1. Start with two or three straight, parallel four-level drops. Space their lips **5 to 24 cells** apart. The ramps need clear, level landings between them. Keep the first approach and the final exit open too.
2. Choose **Height → Ramp**. Set **Ramp width** to 9 for a three-cell path. The width includes three cells of shoulder on each side. Use **Freehand** for one route. With symmetry on, each copy has to fit.
3. Choose **Connect cliff levels**. Look along the gold line and read the levels in the panel. Where several level ranges fit, use the level list to choose one. For a summit route, select the range covering all three terraces. The arrows try other sides with those same endpoints. If symmetry already opens every side, there may be only one route. Check the usable width if a narrower fit was needed.
4. Turn off **Show ramp routes** to check the ground itself. Press <kbd>Enter</kbd> to cut the entrances in one edit or <kbd>Esc</kbd> to return to your previous view. <kbd>Ctrl+Z</kbd> undoes all the ramps in that edit.

> [!WARNING]
> **No route shows up**
>
> Check for a bend in the wall, a blocked landing or a mirrored copy that won’t fit. Try Freehand, use a narrower width or make a longer straight edge. You can still fit a single entrance at a time using the regular ramp guides.

> [!TIP]
> **Check the exit**
>
> Use <kbd>Alt+3</kbd> and measure a ground route from below the cliff to open land on top. Try a wider path. Then send vehicles up and down in a skirmish. One passable cell can still bottleneck a group.

---

[All guides](README.md) · [Rivers, lakes, and waterfalls](waterfalls.md) · [Atlas home](../README.md)

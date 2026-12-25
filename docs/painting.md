# Paint terrain and edit strokes

[All guides](README.md) · [Find a command](commands.md) · [Map terms](terms.md)

- [Paint directly](#paint-directly)
- [Review a change](#review-a-change)
- [Why did the brush skip a patch?](#why-did-the-brush-skip-a-patch)
- [Which Paint mode?](#which-paint-mode)
- [Brush controls](#brush-controls)
- [Correct the last stroke](#correct-the-last-stroke)
- [Finish the map in a single pass](#finish-the-map-in-a-single-pass)

Ordinary strokes apply when you release the mouse. Undo the last stroke with <kbd>Ctrl+Z</kbd>. Hold <kbd>Ctrl</kbd> as you release for a one-off preview.

## Paint directly

Look for **Auto-apply** under the map. Turn it on to work without an Apply click after every stroke. Drag several separate strokes if you want several undo points. <kbd>Esc</kbd> cancels a drag in progress.

![The Paint tool on Millbrook with natural ground selected and grass, sand and dirt tiles along the bottom.](images/paint.webp)

Press B to open Paint. Compare the tiles in the bottom shelf with the grass and sand beside the water. Try a small stroke on the inland edge first, then check how the new ground meets the shore.

## Review a change

Compare **Before** and **After**, check skipped cells and look at the new routes. Press <kbd>Enter</kbd> or **Apply** to keep it. Press <kbd>Esc</kbd> or **Cancel** to leave the map alone.

Turn Auto-apply off for regular previews. **Preferences → Editing → Preview bulk edits** controls large erasures, bucket fills, pastes and group edits separately. Drawn paths, fitted or narrower entrances, ramp closures, whole hills, connected water, raised approaches and repairs can still stop for review. Saving and applying are separate actions.

## Why did the brush skip a patch?

1. When only part of a stroke fits, look beside **Auto-apply**. The brief message tells you how much changed. After it fades, the skipped count and **See why** remain until you try another stroke or change tools.
2. Click the message or press <kbd>F1</kbd> → **Current tool**. Read the reason above the normal instructions. Nearby cells with the same problem form one area. Use the arrows to step between areas.
3. Choose **Show on map** to highlight the area. The location shows X, Y and elevation Z. The highlight leaves your selection and map intact. Press <kbd>Esc</kbd> to clear it and <kbd>Alt+←</kbd> to return to the original view.
4. When a cell tag is in the way, choose **Inspect cell tag** to read its trigger in the [Logic editor](missions.md). A cell tag can mark a mission objective. Check the mission before moving the tag.
5. To reverse the entire stroke, including the parts that did work, use <kbd>Ctrl+Z</kbd>. If Atlas says **Nothing changed**, there is nothing to undo. In a pending preview, click the skipped count on the preview bar instead.

## Which Paint mode?

| Mode | Use it for |
| --- | --- |
| Ground | Drag a surface onto open ground. Set **Replace** to touch just one existing material. Alt+Shift-click samples that filter. <kbd>X</kbd> swaps your two most recent library choices. |
| Mix | Layer several textures. <kbd>Ctrl+Shift+M</kbd> opens the landscape brush mixer. Try light coverage over a broad patch before adding detail. |
| Clone | Sample compatible flat terrain and scenery. Use this to repeat a woodland edge while keeping the destination height. |
| Tiles | Place a specific terrain piece. Inspect the entire outline before stamping. For changes in height or coastline, start with Height or Water. |
| Clear | Reset a surface, trim the edge of a cliff or drain water. On a high, flat center, this keeps the elevation. Use **Erase → Whole hill** to lower it. |

## Brush controls

- **Round** makes soft shapes. **Square** is useful for straight cliff walls. **Line** connects two points. **Rectangle** covers an area. **Flood fill** spreads across connected matches. Review the extent before filling.
- Press <kbd>[</kbd> or <kbd>]</kbd> to change width, or hold <kbd>Alt</kbd> and drag the right mouse button sideways. Drag vertically to change coverage. Release to keep the settings. <kbd>Esc</kbd> restores the previous values.
- Try **Coverage** at 40% and a **Soft edge** for broken ground. **Build up texture** changes the seed after a stroke. Leave it off to repeat the pattern. The matching wheel controls are <kbd>Ctrl+wheel</kbd> and <kbd>Ctrl+Shift+wheel</kbd>.
- **Blend terrain edges** fits transitions around a material. Keep it on for normal work. Turn it off to place intentional hand-drawn transitions. Red in the cursor indicates skipped cells. Pause over a large area to see the artwork.
- Edges can change how a tank moves or where you can build. When a brush blends a neighboring waypoint, cell tag or raised bridge lane, Atlas checks the ground beneath any ore. It can update the border art there when the material and rules stay the same. Painting a new material directly on a start can still change its movement and building rules. Check it in **Balance**.
- **Symmetry** affects the actual edit. Rotate 180° is useful for two players. Mirror left/right, mirror top/bottom and Four corners serve other layouts. Check every copy before releasing. Switch back to Freehand for independent changes.

## Correct the last stroke

For a waterfall, choose [Adjust waterfall](waterfalls.md#make-a-double-cliff-waterfall) on the status bar to reopen the height diagram and controls.

1. Choose **Adjust stroke** or <kbd>Ctrl+Shift+J</kbd>. Change the width, density or seed where available. **Move** shifts the whole stroke.
2. Choose **Fit curve** to turn a freehand line into an approximate path. Drag a point, click a segment to insert one or focus the map and use Ctrl with the arrows to nudge it.
3. Drag the divider to check your change. **Reset** restores the original stroke. **Review on map** shows the proposal. An adjustment to an already applied stroke has its own Undo step.

Adjustment history is temporary and belongs to this tab. For a shape you’ll need later, use **Save path** in <kbd>F2</kbd>. For a precise version of a map, [make a snapshot](saving-and-recovery.md).

## Finish the map in a single pass

Press <kbd>Ctrl+Shift+T</kbd>. Pick a look and inspect the split view at a shore, a cliff and a deposit. Adjust the patch size, shore width, ground under ore, wear and response to trees. Pick **Entire map**, an available selection, or **Use as brush**. A finish can change thousands of cells. Look at build space in Balance if the map has custom ground rules.

For a familiar texture, select at least 16 compatible ground cells and search Commands for **Sample terrain**. Adjust the share of each material. **Outside** keeps your source selection intact. You can save a sample locally or paint with it.

---

[All guides](README.md) · [Shape rolling ground, cliffs and ramps](cliffs-and-ramps.md) · [Atlas home](../README.md)

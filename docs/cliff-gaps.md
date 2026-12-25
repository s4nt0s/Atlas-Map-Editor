# Repair black gaps in cliffs

[All guides](README.md) · [Find a command](commands.md) · [Map terms](terms.md)

Black spots along a hill can appear when the game still has a four-level drop but some of the cliff artwork is missing. Choose whether you want to keep, trim or lower the hill.

> [!TIP]
> **Fastest repair**
>
> Press <kbd>E</kbd> and choose **Repair cliff gaps…** if it appears. Choose **Preview fix**, inspect the map, then press <kbd>Enter</kbd>. <kbd>Esc</kbd> cancels. <kbd>Ctrl+Z</kbd> reverses a repair you applied.

A black band that follows a hill edge can mean the upper and lower ground no longer meet. Painting grass alone leaves that height difference in place.

## Keep the height

1. Save a copy. Connect the matching game files and choose **Game art** above the map. Look in **Erase**, **Height** or **Paint → Clear** for the repair button.
2. Alternatively open **Checks** with <kbd>F8</kbd> or <kbd>Ctrl+F8</kbd>. Choose **Missing cliff faces**. Use **Before**, **Split** and **After** to compare the site. A site may include several cells and connected cliff pieces.
3. Choose **Preview fix**. Check that it fills the gap in the intended place. <kbd>Enter</kbd> applies it as one edit. If you only wanted to inspect, press <kbd>Esc</kbd>.
4. Run Checks again. Inspect both the game view and Navigator, then save a new project. Re-export the game map to get the repair into your playable file.

![Missing cliff faces selected in Map checks. Split shows a black gap before repair and continuous rock after repair.](images/checks.webp)

Select Missing cliff faces and choose Split. On this copy of Atlas Wide Falls, the proposed fix restores 14 cells at their original heights. Inspect both ends of the new face before applying it.

## Choose what you want left behind

| Desired result | What to do |
| --- | --- |
| A smaller hill | **Erase → Terrain pieces**. Drag across the edge. Atlas lowers the cut and rebuilds the face. A front face has a foot you can brush too. A one-cell brush may need adjacent pieces to form a legal corner. |
| Flat ground | **Erase → Whole hill**. Click the top or face of an enclosed, empty hill. Check the outline, then press <kbd>Enter</kbd>. This lowers one hill by four levels and removes complete ramps. Symmetry is off for this operation. |
| A closed entrance | **Height → Ramp** or **Erase → Terrain pieces**. Click the existing ramp once. Check for another path up. Choose Freehand to close only one mirrored entrance. |
| New grass on top | Choose **Paint** and a ground material. Painting or clearing a surface in the middle of a hill keeps the elevation. Start a trim on the edge. |

## Fix a smaller ledge

Even a one-level step can leave a narrow gap. Where there’s no four-level cliff to restore, open **Checks → Uneven slope edges**. You may also see **Check slope edges…** in Erase or Height.

1. Use **Split**. On clear ground, Atlas raises the low corners just enough to meet the crest. A slope can extend beyond the highlighted edge. Keep an eye on roads, building space and access.
2. Use **This site** to repair one place at a time. **All sites** includes the places Atlas can fit. Check how many it will skip.
3. Choose **Preview fix** and press <kbd>Enter</kbd>. If the shape is wrong, press <kbd>Esc</kbd>. On existing maps a join may be hidden by a special tile or intentionally overlap. Leave it alone if it looks and plays correctly.

## If Atlas keeps a piece

Show and unlock terrain in <kbd>L</kbd>. Check region locks and turn off **Constrain tools to selection** if the boundary is too tight. Check for objects, waypoints, starts and overlays. If a mission uses a cell tag, inspect its trigger in [Logic](missions.md). Keep a working trigger in place and trim a smaller area. Remove a road before closing a ramp. On stacked terraces lower the highest one first. For sea cliffs use **Water → Island**. For a bridge use **Roads → Remove**.

> [!WARNING]
> **No missing-face warning?**
>
> Switch to Elevation and compare the levels. An unknown mod tile, ice, a map margin or missing game artwork needs different handling. Check the game and art pack before editing. If the gap appeared one stroke ago, Undo is the safest starting point. [See the troubleshooting steps.](troubleshooting.md)

If the dark strip follows the outside of the whole map, check the [unplayable border](map-properties.md) before changing the hill.

---

[All guides](README.md) · [Shape rolling ground, cliffs and ramps](cliffs-and-ramps.md) · [Atlas home](../README.md)

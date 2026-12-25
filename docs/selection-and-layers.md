# Selections, layers, and symmetry

[All guides](README.md) · [Find a command](commands.md) · [Map terms](terms.md)

A selection records an area. A constraint limits the brush. A lock keeps a layer or region protected while you work elsewhere.

## Mark, grow and protect an area

Press <kbd>S</kbd> and drag. Shift-drag adds cells. Alt-drag subtracts. Choose **Save area** to keep it with the project. <kbd>Esc</kbd> clears a selection. <kbd>Ctrl+Alt+Z</kbd> brings back the previous area and the tool constraint in this tab without undoing a map edit.

Choose **Constrain tools to selection** to keep editing inside. To use a compatible brush on every selected cell, choose it and press <kbd>Ctrl+Enter</kbd>. The result opens for review without extra mirrored copies. This is useful for thin areas you can’t cover in one drag.

> [!WARNING]
> **Give fitted terrain a margin.** The constraint also clips automatic edge repairs. If a shoreline or cliff won’t fit, include both sides of the edge or release the constraint before trying again.

## Select by distance

1. With **Mixed grove** selected, press <kbd>Ctrl+Shift+F</kbd>. Choose **Riverbanks**.
2. Adjust the distance from water. Try **Around starts** at 9 and **Along routes** at 2. These buffers leave the bases and estimated paths clear. Straight-line distances use the grid.
3. Click a highlighted patch to isolate it. Click again to include all patches. Choose **Preview grove** to test the brush, or **Use selection** to work on the cells yourself. Combine a second search with Overlap or Subtract to refine it.

## Copy, move or reflect

| Action | Steps |
| --- | --- |
| Copy and paste | <kbd>Ctrl+C</kbd>, then <kbd>Ctrl+V</kbd>. Choose layers, height and owners. Rotate with <kbd>R</kbd> or <kbd>Shift+R</kbd>. Check the outline and any skipped pieces. Use a compatible game, theater and art pack across tabs. |
| Turn the selection | Press <kbd>R</kbd> for a right turn or <kbd>Shift+R</kbd> for a left turn. Check the preview before committing the new orientation. |
| Remove trees, keep ore | Select the area and press <kbd>Del</kbd> to remove objects. To include resources and other removable overlays, use <kbd>Shift+Del</kbd> or **Clear objects and overlays…**. Inspect the preview, then press <kbd>Enter</kbd> or cancel with <kbd>Esc</kbd>. |
| Move or swap | <kbd>Ctrl+M</kbd>. Place the center with a click or drag. Nudge using Ctrl and the arrows. Moves may overlap. Swap needs two separate areas. **Grow** includes complete footprints. Include a flat border when moving a landform. |
| Reflect a side | <kbd>Ctrl+Alt+M</kbd>. Choose a direction, gap and layers. Include landforms only when you want complete terrain groups. **Replace** can clear objects without a matching copy. Inspect exceptions before applying. |
| Lock or hide | Use <kbd>L</kbd> for layer controls or **Lock** for a selected region. Hiding lets you see underneath. The game export still includes hidden objects. A lock or hidden layer can block your brush. |

![The Layers panel with Scenery hidden while Soviet buildings, tanks, infantry and ore remain visible on Millbrook.](images/layers.webp)

Scenery is hidden here. Use the eye beside Scenery to bring the trees back. If you can see a tank but cannot move it, check the Units lock and any protected area.

Shift-click a layer to isolate it. Hiding layers only changes this tab. **Reset view** restores the project’s visibility settings. To open the map this way next time, choose **Save as project view** and save your project. Saving a view and changing a lock both support Undo.

## Use a drawing as a reference

Press <kbd>Ctrl+Alt+I</kbd> or drop a PNG, JPEG or WebP onto the map. Align two landmarks, set opacity in Layers and use <kbd>Q</kbd> to toggle it. The reference stays with the open tab. Keep the original image separately.

In the reference dialog, use **Select** for colors. Alt-click isolates one patch. **Paint** assigns a tool to each swatch. Adjust tolerance and inspect boundaries. For a grayscale drawing, try **Heights** on open ground and check the resulting slopes.

---

[All guides](README.md) · [Size, theater, and game rules](map-properties.md) · [Atlas home](../README.md)

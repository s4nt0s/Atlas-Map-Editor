# Size, theater, and game rules

[All guides](README.md) · [Find a command](commands.md) · [Map terms](terms.md)

- [Choose a game when opening a map](#choose-a-game-when-opening-a-map)
- [Name the map](#name-the-map)
- [Give a base more room](#give-a-base-more-room)
- [Black strip around the outside](#black-strip-around-the-outside)
- [Turn summer into winter](#turn-summer-into-winter)
- [Change the game or the rules](#change-the-game-or-the-rules)
- [Test a mod’s resource and bridge IDs](#test-a-mods-resource-and-bridge-ids)

Try a larger base area or a winter version in a separate tab. Save the original first so you can start another variation from it.

## Choose a game when opening a map

A `.map` file on a shared terrain such as Temperate can belong to either game. If Atlas asks, choose the game the map was made for and click **Open map**. Check the art, units and rules. Saving a project remembers this choice.

## Name the map

Press <kbd>Ctrl+I</kbd>. Set **Map title** and **Author**. Click outside a text field to commit it. On a skirmish map check **Game mode**. Open **Gameplay rules** to control options such as ore growth and destructible bridges. In **Project notes**, jot down a test idea or add a pin to the map.

![Map properties beside the snow-covered streets of Switchback showing the title, game, theater and dimensions.](images/properties.webp)

Switchback uses the Snow theater. Compare Playable with Full map before resizing. The extra space includes the margins outside the area players use.

## Give a base more room

1. Choose **Resize**. Add eight to **Playable width** and eight to **Playable height**. Leave the anchor on **Center** for four more cells on each side. Choose **Left edge** to place the extra width on the right. An anchor marks what stays fixed.
2. Check the preview. Atlas keeps the original playable terrain inside the new bounds and fits new ground transitions, banks, slopes and cliff faces where space allows. **Reset bounds** returns to the source dimensions.
3. Click **Open resized copy**. Give it a distinct title, run [Checks and Balance](balance.md) and save a new project. Review custom scripts for any coordinates that refer to the old map.

> [!WARNING]
> **Check what a crop will remove.** A cut through a bridge removes the deck from the copy. The approach roads may still be there. Cropped objects, waypoints, locks and other losses are listed before you confirm. Terrain just outside play can remain in the border to support a cliff or a bank. To restore cropped content, return to the original tab.

## Black strip around the outside

Flat maps need at least one border cell on each side and three at the top and bottom to cover the view. Choose **Add missing border** when available. This changes the unplayable space. Raised ground near the bottom can need more space. The full map can be up to 256 × 256. If the extra margin will not fit, make the playable area smaller or adjust another margin. For dark diamonds inside a hill, use [Repair black gaps](cliff-gaps.md).

## Turn summer into winter

1. With game art connected, press <kbd>Ctrl+Alt+Y</kbd> or choose **Change theater on a copy**. Pick **Snow** from a Temperate map. Give the copy a name. In **Style**, compare the two sides and check the ground palette, lighting and cliff style.
2. Choose **Review** to inspect changes. If there is no safe match, Atlas shows the source and marks the problem cells. Try another theater or replace those pieces on a duplicate. Check the source under [History](saving-and-recovery.md) before making extensive changes.
3. Choose **Access** to compare routes, build space and resources. Check the marked changes and confirm when asked. Choose **Open Snow copy**, then test the result in the target game.

## Change the game or the rules

Choose **Profile → Game compatibility** and **Check compatibility** to compare the current map with the other game. Read the list before opening a copy. A map can depend on an expansion-only theater or unit. Under **Rules profiles** you can save a named set of INI fields on this device. Review the changes before applying them to the map. Use **Edit map INI** for individual sections and keys.

## Test a mod’s resource and bridge IDs

Overlay IDs tell the game what occupies a cell. The same number can stand for different things in different mods. Press <kbd>Ctrl+I</kbd> and choose **Profile → Overlay IDs**. Use the definitions for the intended mod or copy the lists from another open map. Choose **Review overlay IDs** and check the affected cells and resource totals. **Open overlay copy** lets you inspect the change in another tab.

![Overlay ID 102 changes from ore to a sample mod entry on 39 cells. The new resource total is unknown.](images/OverlayIDs.jpg)

In this example the new name is fictional. **Unknown** means Atlas can’t price the mod’s resources. Use your own mod’s lists, check the comparison and confirm at the bottom before opening the copy.

Keep the original until you’ve checked the copy with the matching rules and artwork. Atlas leaves unfamiliar IDs intact. Tools that need to know what an overlay means can be limited on these maps. Use this workflow for intentional changes to the ID lists. Ordinary merges keep the receiving map’s definitions.

---

[All guides](README.md) · [Lighting and sound](lighting-and-sound.md) · [Atlas home](../README.md)

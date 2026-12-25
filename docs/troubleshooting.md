# Troubleshooting and map checks

[All guides](README.md) · [Find a command](commands.md) · [Map terms](terms.md)

If the last stroke caused it, press <kbd>Ctrl+Z</kbd>. Save a separate project before trying repairs on an imported file.

[Atlas won’t start](getting-started.md#download-or-update-atlas) · [Missing WebView2](getting-started.md#missing-webview2-runtime) · [FinalAlert 2 imports](#finalalert-2-map-opens-read-only) · [Black gaps](cliff-gaps.md) · [Scouting stutter](#review-ore-when-scouting-causes-stutter) · [Stuck on export](export-and-playtest.md#when-a-game-export-is-blocked)

## Read the map checks

Press <kbd>F8</kbd> or <kbd>Ctrl+F8</kbd>. Filter by **Errors**, **Warnings** or **Notes**. Select an item and step between sites with <kbd>[</kbd> and <kbd>]</kbd>. Use **Show site** to inspect the location. Where available, compare **Before**, **Split** and **After**. Choose **Preview fix** to see the proposed changes on your map. Press <kbd>Enter</kbd> to apply or <kbd>Esc</kbd> to cancel.

| Symptom | First things to try |
| --- | --- |
| The playable area is invalid | Press <kbd>F8</kbd>. If offered, choose **Repair area on copy**. Enter left, top, width and height separated by commas. The starting suggestion covers the full grid. Check the original margins before choosing **Create copy**. Review the starts and preview on the new copy. The old declarations remain as comments. |
| The game pauses while scouting | Check [ore on flat ground](troubleshooting.md#review-ore-when-scouting-causes-stutter) first. Compare a new test copy with the old route, including ground you already explored. Check Logic if a pause coincides with an event. |
| Black diamonds along a hill | Open [Repair black gaps](cliff-gaps.md). Use Split to check for a missing face. Restore the wall to keep the hill, or remove the whole hill if you want flat ground. |
| Thin slivers along a small rise | Check **Uneven slope edges**. Use **Preview fix** to extend the low side when there is room. See [Repair black gaps](cliff-gaps.md) for the steps. |
| A river left sand, lawn or ice along the bank | If you just drained it, Undo. Use [Whole lake or river](waterfalls.md) and try Clear bank paint. For small patches, choose Erase → Terrain pieces. |
| The deck is gone but both ramps remain | Under [Roads → Remove](roads-and-bridges.md) choose Restore cliffs or Lower approaches. Click a remaining bridgehead. Keep both ends and all lanes in the editable area. |
| Paint or Erase does nothing | Finish or cancel the current preview. Choose Design. Show and unlock the layer. Check region locks, selection limits and the Replace filter. For cliffs, pick **Terrain pieces** and touch the edge. |
| An extra copy appears | Look at Symmetry. Choose **Freehand** to paint once. Check the settings of a recalled quick tool. |
| My map seems to have vanished | Press <kbd>F</kbd>. Restore panels with <kbd>Tab</kbd> after focusing the canvas. Show the relevant layer. Switch back to Game art or Survey. Check which map tab is active. |
| No room for an entrance | Try a wider edge, remove any decorations on the approach, enable ramp guides or use **Freehand**. [Fit a landing](cliffs-and-ramps.md) on an existing curve. |
| I can’t fit a double waterfall | Choose [Water → Falls → Double](waterfalls.md#make-a-double-cliff-waterfall). Start in Temperate. Leave the ground above and below clear. Try **Find a spot** or lower the width and shorten the pools. Choose **Try Twin Falls** for practice. |
| A ramp stops halfway up | Use [Connect cliff levels](cliffs-and-ramps.md#connect-cliff-levels) and read the levels in the preview. Remove objects from the landings and leave at least five cells between parallel lips. |
| A shore won’t drain | Remove any crossing first. Leave enough space for a new shoreline. A waterfall, sea cliff or elevated island needs its own Water mode. |
| A bridge won’t fit | Use a straight channel with three level lanes. Turn the crossing with <kbd>R</kbd>. Reduce approaches, check both banks and try Freehand. Use the Elevated setting for a raised span. |
| Odd patches at the edge of grass | Check **Blend terrain edges**. **Custom terrain edges** is a note that automatic blending would differ. Compare the proposed fix. If **Checks** says the edge protects movement or building rules, you can leave it alone. Inspect that spot in **Balance** before repainting. |
| A whole tile changed outside my brush | A cliff, shore, ramp or structure may require several cells. A complete piece avoids loose corners. Review the actual outline and skipped count. Use Undo to try another position. |
| Player numbers skip a slot | [Renumber starts](player-starts.md) or replace the missing player. Resolve any protected script or owner references before changing a used slot. |
| The map is read-only or art is missing | Check the selected game, required expansion, theater and local pack. Run **Game files & diagnostics**. Search for **Artwork report**. Keep an untouched copy of unknown or modded files. |
| A preview looks striped | Re-export the game file. Use a fresh thumbnail if the original is damaged. In CnCNet, use the matching unnumbered PNG alongside the current map. |
| The wrong version appears in game | Open <kbd>F5</kbd>, check the last test name and make a new test copy if needed. Match the mode. Reopen the client’s skirmish list. Verify that you’re playing the new title. |
| F8 does nothing | Try <kbd>Ctrl+F8</kbd> or click **Checks** at the bottom. A keyboard utility may own a function key. Look up the current binding with <kbd>Ctrl+K</kbd>. |
| A shortcut feels wrong | Leave the text field or dialog first. Open Preferences → Keyboard shortcuts. Check the current tool and restore a binding if needed. |

### FinalAlert 2 map opens read-only

FinalAlert 2 can store a map ID in the checksum field. You can already inspect and [sample waterfalls](waterfalls.md#learn-from-a-waterfall-in-another-map). Choose **Edit a copy** in the banner to recalculate the checksum in a separate tab. The original stays open. Run **Checks** and keep a separate name when exporting. If Atlas finds a damaged ending, review what will be omitted before creating the copy.

## Review ore when scouting causes stutter

A stock ore field can look right and still cause a pause when a unit or new building reveals it. Each ore cell stores a variant number and a separate amount. On flat ground, some older maps use variants reserved for slopes.

### Before · cell 55, 89

Overlay **119** · slope slot

Density **7** · flat ground at height **2**

### After · cell 55, 89

Overlay **107** · flat slot

Density **7** · flat ground at height **2**

1. Select **Checks · Review ore** at the bottom, or press <kbd>F8</kbd> and pick the warning for slope variants on flat ground. On a checksum-locked map choose **Edit a copy**. The original stays untouched.
2. Use **Show all** to locate the cells on the map, or stay in Checks and use <kbd>[</kbd> and <kbd>]</kbd> to inspect one site. Read the proposed numbers. **Split** can show two identical pictures because Atlas only offers a swap when the graphics match.
3. Choose **All sites** for the selected family or **This site** for one cell. When several families need repair, **All families** includes them in one edit. Review the skipped count. Resources must be visible and unlocked. Region locks and a selection limit can also protect cells.
4. Choose **Preview repair**. Press <kbd>Enter</kbd> to apply or <kbd>Esc</kbd> to cancel. <kbd>Ctrl+Z</kbd> undoes the whole repair. Check again for remaining warnings. Save your project and make a fresh <kbd>F5</kbd> test copy or export a new game file.

Actual ramps, missing parts, uncertain rules, custom packs and records without terrain stay unchanged. Connect the correct game files or inspect the original map. The repair includes valid flat terrain in the hidden border. It preserves amounts, including zero. Unusual density and blocked resources have their own checks.

Project saves preserve your work. Game exports and map pools ask before keeping flagged IDs. Only keep them if you have checked their purpose. A clean ore check rules out this particular pattern on verified ground. Other causes of pauses are possible.

## Check repeated events

If the game stalls when an event runs, press <kbd>F8</kbd>. Select a script warning and choose **Open logic**. Atlas takes you to the first affected trigger. Review the other names in the warning too. The editor leaves those records intact until you change them.

- **Circular trigger links** means following **Linked trigger** leads back to a record you already visited. Choose **No link** where the chain should end.
- **Fire trigger loop** means one or more actions call back into the same trigger. Consider enabling the target and giving it a separate condition.
- **Repeating timer with no delay** means the tag repeats with only **Elapsed time** set to zero and no matching stop action. For a startup effect, try **Once**. For a repeating effect, choose the intended delay. Test the result in the game.
- **Check Permit victory** highlights an old action that can hold up a win. Review the intended win conditions on a copy before deciding to change it.

For a reveal, check the selected waypoint in Logic. Reveal near waypoint uses a number. A trailing A in the raw record can be unused. Sounds and camera jumps instead use a letter code. The form displays the active point and its code together.

## Report a repeatable problem

Start from a fresh copy and write down the game, theater, brush size, symmetry, whether Auto-apply was on and the exact clicks that caused it. Include a before and after picture, version and build ID from About. Preview the support report in diagnostics before sharing it. Leave out credentials, unrelated files and game archives.

[Report an Atlas bug](https://github.com/s4nt0s/Atlas-Map-Editor/issues/new?template=bug_report.md) · [Review what you share](privacy.md)

---

[All guides](README.md) · [Save, recover or discard a project](saving-and-recovery.md) · [Atlas home](../README.md)

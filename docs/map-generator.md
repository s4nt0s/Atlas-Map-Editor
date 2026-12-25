# Generate a map or a Quick Match batch

[All guides](README.md) · [Find a command](commands.md) · [Map terms](terms.md)

- [Generator and gallery](#generator-and-gallery)
- [Choose a version](#choose-a-version)
- [Study and generate Quick Match maps](#study-and-generate-quick-match-maps)
- [Describe a map offline](#describe-a-map-offline)
- [Sketchbook away from the editor](#sketchbook-away-from-the-editor)

Choose a river, a ridge or a town that creates a decision. Sketch the important routes, compare several layouts and then refine one by hand.

## Generator and gallery

For gentle elevation, press <kbd>Ctrl+G</kbd> and open **Land → Rolling ground**. New layouts start with it off. Switching it on starts at **Subtle**. Try **Highlight gentle slopes** in the game preview to see where the hills fit and what percentage of playable cells use gentle slopes. Choose **Rolling** or **Rugged** for a stronger effect. Leave **Cliffs & plateaus** at 0% if you want only gentle changes on a new layout.

**Reroll hills only** changes the hill seed while keeping the layout, starts and resources. **Follow the map seed** links the two seeds again. To compare, switch Rolling ground off and back on while the generator is open on the same map seed. Atlas restores the last hill settings. Save the plan with the switch on to keep those settings. To reserve space before adding hills, [paint them later](cliffs-and-ramps.md#add-rolling-ground-without-cliffs).

Press <kbd>Ctrl+G</kbd> or choose a starting template with <kbd>Ctrl+Alt+G</kbd>. Pick a layout, game, theater, players and playable size. For competitive ideas try **1v1 circuit**. The same seed and recipe let you revisit a plan. **Reroll** changes its arrangement.

![The Generator’s Game tab shows Willow Creek, with a town between two lakes and player starts on opposite sides.](images/generator.webp)

Use Plan to sketch the layout. With the matching game files connected, switch to Game to inspect the fitted terrain. On Willow Creek, the two lakes leave a narrow route through town. Check Ground routes and Start value gap below the preview.

Open **Sketch**. Draw a river, pin a bridge and draw the road leading to it. **Edit paths** lets you drag a point. Shift-drag to move the path. Click a pin to change it or check where the pieces actually fit. Try a Town and a Tech landmark with enough space around them.

Keyboard users can focus the drawing, aim with arrows, hold Shift to move farther, press Space to set a bend and press Enter to add the stroke. Backspace removes the latest bend. Esc clears the unfinished stroke.

## Choose a version

- **Try variations** compares three seeds. **Seed search** can rank a batch by opening economy, building room or routes when bridges fail.
- **Refine** lets you compare a revision with the current plan. Uncheck suggestions you don’t want. Choose **Use changes** to return to the generator. **Undo revision** is available before making further edits.
- Choose **Create map** to continue in the editor. To reroll just part of an eligible map, select an area with <kbd>S</kbd>, search Commands for **Regenerate region**, choose layers and review the boundary.

![A close view of the generated city on Four Corners, with civilian vehicles, towers and a paved street grid.](images/neighborhood.webp)

In Four Corners, the streets pass between tall buildings and parked vehicles. Zoom in on the junctions of your chosen map. Look for scenery that closes an exit or hides the approach to an important building.

## Study and generate Quick Match maps

Connect your game folder. Choose **Quick Match** on Home or press <kbd>Alt+Q</kbd>. Try **Make seven QM maps**. Use any whole number from **1 to 32** per batch. Choose a game, 1v1 or 2v2 and a reference pool. Press **Generate 7 maps** to measure the pool and make original drafts. The whole process runs on your computer.

To follow the [tour at 0:38](tour.md#follow-the-tour), pick three local maps in **Study**, choose **Use my picks** and try `Make 5 QM maps for 1v1 on temperate, seed 265189`. Your references, map settings and game version can affect the results.

Already editing? Press <kbd>Ctrl+K</kbd>, type a request and press <kbd>Enter</kbd> to start. You can also use <kbd>Ctrl+Shift+G</kbd> and **Local**. Include “QM”, “Quick Match” or “ladder” there so Atlas knows you want a batch.

| Try this | What Atlas does |
| --- | --- |
| Make a QM map | One duel. A plural request without a number, such as “Make QM maps”, starts with four. Use any whole number from 1 to 32. The limit applies to one batch. |
| Make 5 QM maps for 2v2 on snow, no oil | Looks for maps with four starts, uses snow and leaves out oil derricks. Select the matching game first. |
| Make 3 asymmetric QM maps like “Sand Cape”, seed 751 | Looks for an installed title, filename or saved study with this name. Substitute one on your computer. Quotes help with numbers and commas in names. |

The local prompt recognizes common English map terms. Check the map count, format, game and summary below the prompt. Extra words may be ignored. Change the settings before generating. For other player counts or a hand-drawn layout use <kbd>Ctrl+G</kbd>.

Try **Make 3 QM maps with gentle slopes, no cliffs** or set **Rolling ground** for a batch. Study shows the share of gentle slope tiles when Atlas recognizes the terrain. You decide whether to add any to your own maps.

### Pick references and read the routes

The ladder lists come from CnCNet’s installed catalog. They can differ from the current online rotation. Press <kbd>Ctrl+Shift+O</kbd> and filter by **Quick Match** to browse them. Select a map and choose **Study map**. Atlas leaves the file alone, including maps locked for editing. A few ladder maps have multiplayer disabled. The study explains when it infers the starting slots from their waypoints.

In **Study**, search by name or creator and select a row. White paths connect nearby starts. Gold paths lead to the first ore. Choose **First ore** to isolate the mining trips. **Terrain** hides both paths. Scroll down for observations on the opening, crossings and terrain.

![Quick Match with three skirmish maps checked. Millbrook is selected, so the route diagram on the right shows Millbrook.](images/study.webp)

Select a row to change the diagram. In this example, Use this map chooses Millbrook alone. Use my picks keeps the three checked maps, including Cedar Reach and Tidewater.

Study any readable skirmish map with two to eight starts. To build a batch, pick maps with two starts for 1v1 or four for 2v2. Without a ladder list, choose **All skirmish** and make your own selection. **Atlas defaults** uses built-in targets. Both paths require compatible game files to build maps.

### Find a pattern you want to reuse

Choose **Use my picks** and then **Study pool**. Atlas skips unreadable maps, unsuitable openings and duplicate playing fields. Inspect the reported counts. Open **Measurements and ranges** for the median and middle half of values such as opening credits, first ore distance, building room and water coverage.

![The Quick Match Create tab shows three usable references under My picks and a request to generate five maps.](images/pool.webp)

Three references can inspire five drafts. Compare size, opening income and water coverage before choosing Generate 5 maps. Atlas uses measurements from the references. Their terrain and scripts stay with the originals.

Choose **Save study**, type a short name such as “Weekend duels” and choose **Save locally**. Use **Reference pool** or type “make 6 QM maps like Weekend duels” next time. The saved study holds the name and measurements. It will keep its original values if the maps change. To refresh, measure the maps again. To remove a study, choose the matching format, select the saved name and confirm **Delete study**.

### Choose which drafts to keep

A slot can take up to six tries. **Stop** keeps finished work. In **Review** choose **Retry** to fill open slots. Expand **Screening report** to see why a layout missed the checks. If several are still open, try a larger map or fewer bridges. **Reroll** replaces only the selected slot and keeps the old draft if the new attempts fail.

![Quick Match shows five Game art thumbnails. The selected draft, Juniper Heath, has a dense city in the center.](images/quick-match.webp)

Game art shows the buildings and lakes on Juniper Heath. Both players have $26,675 within 16 ground steps. Switch to Routes to check how the streets affect travel, then open the draft to inspect the junctions.

**Opening** counts resource credits within 16 estimated ground steps. **Growth** adds the next 16 steps. **Build** counts usable cells in a 15 × 15 area. **Claim gap** compares resource value closest to each side, ignoring ties. For 2v2, set teams to **1 + 2 against 3 + 4** in the game lobby. The estimates for rivals and claims assume those teams.

Each accepted draft needs a reachable first ore field within ten steps, at least $8,000 nearby and at most a 3% opening gap. Atlas also checks building room, longer-term income and a ground connection with bridges down. Expand **Checks and generator notes** for the details. Estimates cannot predict faction advantages, actual miner timing or how players use a choke point. Play each side before recommending the map.

- **Edit plan** returns to the generator with the sketch marks. **Open draft** opens a separate map you can paint, save and test. Return with <kbd>Alt+Q</kbd>.
- Use **Star** and **Export starred** for a shortlist. **Export all** includes every completed slot even when the starred filter is on. Extract the ZIP and open `Start.html` to browse. Open a file in `Projects` to edit, or one in `Plans` to rebuild. `Maps` holds the CnCNet files. Read `Field notes.txt` alongside `Matches.csv` and `Starts.csv`.
- **Clear batch** removes the current shortlist from memory. Open drafts, exported files and saved studies stay intact. Export your favorites before starting over or quitting Atlas. Nothing is installed or published automatically.

## Describe a map offline

Press <kbd>Ctrl+Shift+G</kbd> and choose **Local**. Try “2v2 on a river, two bridges, dense forest at sunset. Seed 42.” The local parser recognizes common English map terms and ignores unfamiliar phrases. Read **Recognized settings** and check the live plan. Set teams in the game lobby.

Use **Revise** to try “widen by 12 and reduce water to 20%”. Compare the two layouts. Check which suggestions to keep. Verify starts, water, roads and landmarks when you switch from the sketch to game terrain.

## Sketchbook away from the editor

[Download Atlas Sketchbook](https://github.com/s4nt0s/Atlas-Map-Editor/releases/latest/download/Atlas-Sketchbook.html) and open the HTML file in a browser. Choose **New**. Pinch or use the wheel to zoom. Pan with two fingers or a middle drag. Export an original plan PNG or JSON and open it in Atlas. Keep the original file. Some websites and image editors strip the recipe from a PNG.

> [!WARNING]
> **OpenRouter is optional and can cost money.**
>
> Choose Local for offline work. The desktop OpenRouter tab uses a separate online prompt. If you use it, review the text, model, rates and request limit before **Send one request**. Processing may cost money even if you cancel or discard the answer. Keep private details out of the text. Review the returned recipe and any sketch marks before creating terrain.

[What Atlas stores and what goes online](privacy.md)

---

[All guides](README.md) · [Check competitive balance](balance.md) · [Atlas home](../README.md)

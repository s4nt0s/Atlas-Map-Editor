# Build your first 1v1 map

[All guides](README.md) · [Find a command](commands.md) · [Map terms](terms.md)

You’ll need [your game connected](getting-started.md) and the default shortcuts. Use <kbd>Ctrl+Z</kbd> to undo a stroke. By step 4, each player should have $15,000 of ore nearby.

Here’s the goal. Start with the river and its two crossings. Leave the trees until you know where the tanks need to go.

![Copper Crossing in Design. Each player has a plateau, an oil derrick and two ore fields. Two paved bridges cross the river.](images/copper-done.jpg)

## 1. Start a blank game map

Press <kbd>Ctrl+N</kbd> → **Blank**. Choose Red Alert 2 or Yuri’s Revenge, Temperate, two players and **86 × 76** playable cells. Enter “Copper Crossing” and choose **Create map**. Press <kbd>F</kbd> to frame it. The coordinates below use the game grid shown under your pointer. They assume these dimensions and default margins.

## 2. Carve the river

Press <kbd>W</kbd>. Choose a round brush **9 cells** wide, leave Symmetry at **Freehand** and turn on **Continue past map edges**. Hold <kbd>Shift</kbd> and drag straight down through the middle, from about `59,60` to `134,135`. Keep the pointer inside the visible map. Hold <kbd>Ctrl</kbd> as you let go of the mouse to review the banks. Press <kbd>Enter</kbd> to apply.

If the channel looks too wide, try **Adjust stroke**. Cancel that comparison to leave it alone. In the next step, a clear stretch with two parallel banks matters more than an exact coordinate.

## 3. Make two crossings

Press <kbd>D</kbd> → **Bridge**. Choose **Low** and **Paved**. Leave **Repair huts** off for this example. Set **Paved approaches** to **8** and **Symmetry** to **Rotate 180°**. Hover over the upper part of the river near `80,81`. Check both proposed spans, then click once. Keep Rotate 180° for the paired edits below.

![The Roads tool previews two bridge decks and eight-cell approaches when the pointer is at 80,81.](images/copper-bridges.jpg)

Look for **2 bridges** in the preview. Trace each road onto clear ground on both banks. If you see only one bridge, check **Rotate 180°** and try a straighter section of river.

<details>
<summary>What changes if I turn on Repair huts?</summary>

![A close view of the upper bridge with a repair hut at each end.](images/crossing.webp)

Atlas places a hut beside each end of the deck where there’s room. Leave the neighboring ground clear so an engineer can reach it.

</details>

## 4. Give both starts an opening

1. Press <kbd>P</kbd> → **Players**. Select Player 1. With Rotate 180° on, click open land on the left near `62,115`. Look for Player 2 on the opposite side.
2. Press <kbd>M</kbd> → **Field** → **$15k**. Click near `72,115`. Leave a clear lane between the construction yard and the field.
3. Open **Balance** with <kbd>Alt+3</kbd>. Compare nearby income at 16 cells before adding more deposits. Return with <kbd>Alt+1</kbd>. Save a copy with <kbd>Ctrl+Shift+S</kbd>.

![Balance shows a route over the upper bridge, 212 build cells and $15,000 of nearby ore for each player.](images/copper-balance.jpg)

With the example placements, each side has **$15,000** within 16 cells and the **Starting value gap** reads **0.0%**. The line shows one route. Try **Test bridges** to check the other crossing.

You can [export and playtest](export-and-playtest.md) now, or add hills, oil derricks and a second set of fields below.

## 5. Shape and trim the high ground

Press <kbd>H</kbd> → **Raise**. Choose a round brush **11 cells** wide. On open ground above the left base, drag horizontally from about `48,95` to `56,87`. Let go to apply. Press <kbd>E</kbd> → **Terrain pieces**, choose **5 cells** and brush across a short part of the front edge. Leave a broad shoulder on the right for a ramp.

Return to <kbd>H</kbd> → **Ramp**. Make sure **Show ramp guides** is on. Choose a width of **9 cells**. On the rounded edge nearest the upper crossing, point near `60,89`. Click when you see a possible landing.

![The ramp preview highlights both entrances. Preview impact reports two landings with no new warnings.](images/copper-on-ramp.jpg)

Look for **Fit 2 landings**. Check both openings before pressing <kbd>Enter</kbd>. If the opposite ramp won’t fit, press <kbd>Esc</kbd> to cancel a pending preview and try a wider shoulder or a narrower ramp. [See how ramp guides work](cliffs-and-ramps.md#connect-cliff-levels).

## 6. Add reasons to cross

1. Use <kbd>O</kbd> → **Mixed grove** with a 7-cell brush and about 24% coverage. Paint small clusters near the outer corners. Keep the approaches open.
2. Press <kbd>Ctrl+K</kbd>, type `/CAOILD` and press <kbd>Enter</kbd> to choose an oil derrick. With symmetry still on, place one near `74,101`.
3. Switch back to <kbd>M</kbd> → **Field** → **$15k**. Click once near `94,133` for a second pair of fields.

![A neutral Tech Oil Derrick selected east of the gem field on Millbrook. The Inspector identifies it as CAOILD.](images/derrick.webp)

This example from Millbrook shows the Tech Oil Derrick beside a water tower. Press <kbd>V</kbd> and click your derrick to verify `CAOILD` and its owner. Leave a clear path to it for an engineer.

## 7. Finish, test and export

1. Press <kbd>Ctrl+Shift+T</kbd> and compare a **Natural** finish with the original. Choose **Review on map** and press <kbd>Enter</kbd> when ready.
2. Press <kbd>F8</kbd> or <kbd>Ctrl+F8</kbd> for **Map checks**. Resolve any errors before exporting.
3. Return to Balance. The four fields now contain **$60,000** in total. Each player should still have **$15,000** nearby. Turn off **Include bridges**. On this layout, losing both bridges cuts the only ground route. Decide whether you want that outcome.

Save the finished project with <kbd>Ctrl+Shift+S</kbd>. Choose <kbd>Ctrl+E</kbd> → **Map package**. Extract the ZIP and reopen the `.mpr` for Red Alert 2 or the `.yrm` for Yuri’s Revenge in a new tab. Run Checks, then [play from both positions](export-and-playtest.md#play-from-both-starts).

> [!TIP]
> **Try a different match**
>
> Duplicate the map with <kbd>Ctrl+Shift+D</kbd>. Remove one bridge, add a land route around the end of the river and compare the opening again. Keep both versions for a playtest.

---

[All guides](README.md) · [Export and playtest](export-and-playtest.md) · [Atlas home](../README.md)

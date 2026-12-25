# Export and playtest

[All guides](README.md) · [Find a command](commands.md) · [Map terms](terms.md)

- [When a game export is blocked](#when-a-game-export-is-blocked)
- [Pick the right output](#pick-the-right-output)
- [Check the pictures](#check-the-pictures)
- [Stage a test copy](#stage-a-test-copy)
- [Play from both starts](#play-from-both-starts)

Finish the pending edit, press <kbd>F8</kbd> or <kbd>Ctrl+F8</kbd> and inspect each warning. Then make a new game file. Save the project separately.

## When a game export is blocked

Choose **Open Checks** to see the problem. For skirmish, place 2–8 starts on separate playable cells, numbered from Player 1 with no gaps. Avoid water, blocked ground and bridge decks. Check the player count and lobby markers. Missions have their own objectives and player settings.

If the map says **Map type unset**, Atlas found no clear declaration. For a skirmish, review **Use skirmish starts**. Choosing **Preview fix** and then **Apply** makes waypoints 0–7 count as player starts. It keeps their positions. Inspect each one and run Checks again. Use <kbd>Ctrl+Z</kbd> to undo. For a mission, choose **Open Map INI** instead. Set `Basic / MultiplayerOnly` to `0`, apply the change and select the player house in Properties. If the file uses a special loader, check its requirements first.

![An export is blocked because both player starts are missing. Buttons open Checks or save a project or diagnostic file.](images/Blocked.jpg)

Use **Save as project** to keep the draft. When you’re ready to play, press **P**, place the missing starts on clear land and check the map again.

Choose **Back to export** to keep the file type and options. After a repair, recheck the output and any ore warning. To come back later, choose **Save as project**. Use **Save diagnostic .map…** in Export only when someone needs a copy of the problem. A diagnostic file may fail to load.

## Pick the right output

| Choose in Export | What you get |
| --- | --- |
| CnCNet map | A `.map` for the client. Match the selected game profile and the rules you plan to use. |
| Game map | A `.yrm` for Yuri’s Revenge or `.mpr` for Red Alert 2 skirmish. Keep required mod files available. Mission exports have different loading requirements. |
| Map package | A ZIP with game and client formats for a skirmish map, a lobby picture and optional extras. Extract before installing. A picture source is required. |
| Full overview | A large PNG of the terrain and objects. Use <kbd>Ctrl+Shift+E</kbd>. Check visibility in the export preview. |
| Lobby preview | A smaller image for the lobby. Switch off start numbers for CnCNet. The client adds its own clickable markers. |
| Atlas project | An editable copy. A player using only the game needs the matching playable file. |
| Map recipe | The generation settings for an eligible generated layout. Use the project for edits you made afterward. |
| Balance report | A CSV for comparing starts when the required game data and player positions are present. |

![Export sidebar with Game map selected and the output extension on the right](images/Export.jpg)

Read the game name and extension first. When no artwork is connected, an ordinary map file can keep its original valid thumbnail or go without a new one.

The map title is what players see. **File name** is the name on disk. Choose a new name for each export. Atlas protects existing files. A verified copy means Atlas checked what was written. You still need to test it in the game.

## Check the pictures

When there’s more than one image, use the menu above the picture in Export. Compare **CnCNet lobby PNG** with **Player guide PNG** and **Game thumbnail** when available. Only the guide needs printed start labels for CnCNet.

Press <kbd>Ctrl+Alt+L</kbd> for **Preview studio**. Choose game artwork or a supported local image. Compare the lobby PNG and the smaller game thumbnail. Position labels where they don’t obscure a bridge or base. Save the design and reopen Export.

Enable **Embed updated game preview** for a fresh thumbnail. Turn it off to keep a valid existing one. If an old copy shows stripes in the lobby, make a fresh export. Replace damaged previews when prompted. Resolving conflicting entries may require an intact earlier copy.

## Stage a test copy

1. Connect a CnCNet installation with a **Maps\Custom** folder. Open the skirmish map and press <kbd>F5</kbd>. Verify the output folder. Leave **HD lobby PNG** on for a larger image. Choose **Create test copy**.
2. Use **Copy name**. Open CnCNet, choose **Skirmish**, select the mode Atlas shows and search for that title. If the map list was already open, restart the client.
3. For a Yuri’s Revenge map leave Red Alert 2 Classic off. For a base-game map use the intended Red Alert 2 rules or test the `.mpr` with the original game. Loading in another ruleset cannot verify the target behavior.
4. Press <kbd>F5</kbd> again in this tab to see the last test copy. **Earlier version** means the map changed. Create another copy to test your new edits. Older test files keep their previous contents.

## Play from both starts

- Reopen the exported map in Atlas. Check the lobby picture, player count, theater, essential objects and starts. Run Checks again.
- Build a base at each position. Time the first mining trips. Look for blocked exits or a refinery that can only fit on one side.
- Send a group across each bridge, up and down ramps and through tunnels in both directions. Try a route with a crossing destroyed.
- Play through a full game. Test victory conditions and special rules. Repeat on the other side, save notes and compare with the earlier version.

> [!WARNING]
> **Passing Checks is only one test.** If the client fails, try a stock map with the same game mode and rules first. A failure shared with stock content is a reason to check the client or installation before changing terrain.

---

[All guides](README.md) · [Troubleshooting and map checks](troubleshooting.md) · [Atlas home](../README.md)

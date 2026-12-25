# Install Atlas and open a map

[All guides](README.md) · [Find a command](commands.md) · [Map terms](terms.md)

- [Download or update Atlas](#download-or-update-atlas)
- [With a game installed](#with-a-game-installed)
- [Without game files](#without-game-files)
- [Choose your starting point](#choose-your-starting-point)
- [A short tour without changing terrain](#a-short-tour-without-changing-terrain)
- [Look up a tool while you work](#look-up-a-tool-while-you-work)

## Download or update Atlas

**Updating an existing copy?** Press <kbd>Ctrl+Alt+B</kbd> in your current version to [back up your library](saving-and-recovery.md). Save any open maps you want to keep, then close Atlas. The library stays in your Windows profile when you change the program folder.

1. [Download Atlas for Windows x64](https://github.com/s4nt0s/Atlas-Map-Editor/releases/latest/download/Atlas-Windows-x64.zip). If you’re on the Releases page, choose **Atlas-Windows-x64.zip**. The automatic source archives contain this guide.
2. Right-click the ZIP, choose **Extract All** and pick a new folder. Keep the extracted files together.
3. Open **Atlas.exe**. This portable preview is unsigned. If the WebView2 Runtime is missing, use Microsoft’s [WebView2 Runtime download](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) and choose **Evergreen Bootstrapper**. For offline installation, choose the **x64 Evergreen Standalone Installer**.

## With a game installed

Choose **Locate game**. Use **Find games** or browse to the folder containing `ra2.mix`. For Yuri’s Revenge, choose the installation that also contains `ra2md.mix`. Atlas uses your own game files. Keep a copy of each original map before editing.

![Millbrook’s paved junction, fountain, apartment buildings and trees in Game art.](images/millbrook.webp)

With the game connected, choose Game art above the map. In this view of Millbrook, you can distinguish the street markings, tree canopies and fountain in the square. Switch to Survey any time to compare the same area.

Open **Game files & diagnostics** in Preferences to check available theaters. Atlas reads your local artwork from the game.

## Without game files

Choose **Explore sample**. Survey uses illustrated terrain. Try the camera, notes, saved views, selection, opening estimates or mission logic. You can also sketch a new layout.

Connect the correct game for detailed stamps, terrain painting and accurate object footprints. A dim tool may need a different theater or game.

You can also [download Sketchbook](https://github.com/s4nt0s/Atlas-Map-Editor/releases/latest/download/Atlas-Sketchbook.html) to plan a layout in a browser. Save a plan as a PNG or JSON and [open it in Atlas](map-generator.md#sketchbook-away-from-the-editor).

## Choose your starting point

| Goal | Where to begin |
| --- | --- |
| A blank map | <kbd>Ctrl+N</kbd> → **Blank**. Choose game, theater, player count and playable dimensions. Choose Temperate for [your first 1v1](first-map.md). |
| An existing file | <kbd>Ctrl+O</kbd> opens a map or project. Check the game when opening a `.map` file. Its extension alone cannot tell you which rules it needs. |
| A map from the game | <kbd>Ctrl+Shift+O</kbd> opens Installed maps. Save your own project before editing. Export under a fresh name. |
| Competitive layouts | <kbd>Alt+Q</kbd> opens [Quick Match](map-generator.md#study-and-generate-quick-match-maps). Study local maps and screen a batch of 1v1 or 2v2 drafts. |
| A layout to customize | <kbd>Ctrl+Alt+G</kbd> opens the gallery. <kbd>Ctrl+G</kbd> opens the generator. [Sketch and compare layouts](map-generator.md) before choosing one. |
| A guided exercise | <kbd>Shift+F1</kbd> opens Map school. Choose a lesson and follow its highlighted targets. Try [Twin Falls](waterfalls.md#make-a-double-cliff-waterfall) to build two waterfalls, a river and a bridge. <kbd>F1</kbd> opens help for the tool you’re using. |

![Map school with illustrated practice lessons](images/School.jpg)

Pick a task to practice inside Atlas. Use <kbd>Shift+F7</kbd> to aim at the next lesson target.

## A short tour without changing terrain

1. In the sample **Hazelwick**, choose **Tour saved views** or press <kbd>Ctrl+Alt+V</kbd>. Look for **Saved views** and move to **The old market**.
2. Use <kbd>H</kbd> in the tour to hide or show the controls. Choose **Edit at this view**. Back in Design, <kbd>H</kbd> selects Height.
3. Press <kbd>N</kbd> and click beside the road. Write “Try a route south of the square.” This is a project note. It won’t appear in a game export.
4. Try <kbd>F9</kbd> to see the terrain in relief. Press <kbd>F</kbd> back on the map to frame the full playable area.

![The live map tour on Millbrook with a chapel selected in the list of highlights.](images/tour.webp)

The list changes with the map. Here, choosing the chapel in Millbrook centers the tour on that building. Select Edit at this view to work on the surrounding grove.

> [!TIP]
> **Three useful saves**
>
> <kbd>Ctrl+S</kbd> updates the local library. <kbd>Ctrl+Shift+S</kbd> writes an editable `.atlas` file. <kbd>Ctrl+E</kbd> makes a game file or package. [See what each keeps.](saving-and-recovery.md)

## Look up a tool while you work

Press <kbd>F1</kbd>. **Current tool** explains the pointer and keyboard controls. **Picture guide** walks through an example on its own map. Choose **Handbook** for the complete instructions, even when you have a stroke waiting for review. It opens at your current topic.

Inside the handbook press <kbd>Ctrl+F</kbd> and type a word such as **bridge**. <kbd>Enter</kbd> or <kbd>F3</kbd> moves to the next match. <kbd>Shift+F3</kbd> goes back. Choose **Contents** to start over, **Back to guide** or <kbd>Esc</kbd> to return to quick help, or **Back to map** to continue editing. Outside the app you can open `Handbook.html` beside the program and use the browser’s Find command.

---

[All guides](README.md) · [Build your first 1v1 map](first-map.md) · [Atlas home](../README.md)

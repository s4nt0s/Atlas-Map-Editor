# Your maps and your data

[All guides](README.md) · [Save and recover work](saving-and-recovery.md) · [Atlas home](../README.md)

Atlas works offline without an account. It reads game art from the installation you choose. It has no analytics service and never publishes a map for you.

## What stays on this computer

- **Maps and drafts.** Your library, autosaves and snapshots live in your Windows profile. Before switching computers or clearing application data, save a portable project with **Ctrl+Shift+S** or back up the library with **Ctrl+Alt+B**. [Remove experiments and drafts](saving-and-recovery.md#discard-a-test-or-delete-autosaves).
- **Preferences.** Atlas can remember your game and mod folders, shortcuts, shelves, brushes and recent generator plans. Folder names can include your Windows username. Standalone Sketchbook uses the browser’s local storage for preferences, stars and recent plans. Save a PNG or JSON you can find again.
- **Quick Match.** Atlas studies files from your installation or local catalog. It doesn’t contact matchmaking or send your maps to a model. A saved study contains the name you chose and measurements. To remove it, choose the matching format, select it in **Reference pool** and confirm **Delete study**. Export the drafts you want before closing the window.
- **Playtests.** **F5 → Create test copy** writes a new map and optional PNG to your configured `Maps\Custom` folder. Those copies remain after Atlas closes. **Copy name** uses the clipboard. **Open CnCNet** launches a separate application with its own network and account settings.

## When you use a prompt

**Local** works offline, including Quick Match batches and Sketchbook. You can use it without a key.

**OpenRouter** is an optional desktop feature. **Fetch models** requests an online catalog. **Send one request** sends the chosen model, your prompt and instructions for the response through OpenRouter. Atlas doesn’t attach your map, original recipe, local file paths or game art. Anything you type in the prompt goes with it.

Review the model and rates first. A provider can charge even if you cancel or discard a result. Keep private details out of the prompt. The panel clears the key after a successful request, when you switch to Local or when you leave the panel. After an error, choose **Forget key** if you’re finished.

## Before you share

| File | Check first |
| --- | --- |
| Game map or skirmish ZIP | Review the map title, credit, comments, labels, scripts, custom rules and pictures. Hiding a layer in the editor does not remove it from the game. |
| Atlas project or backup | May include the original map, notes, versions, imported feedback and unfinished edits. Use a [game export](export-and-playtest.md) when someone just wants to play. |
| Plan PNG or JSON | Includes the generation recipe, title, seed and sketch. A site that recompresses a PNG may strip its recipe. |
| Quick Match batch | Contains the new layouts, their previews and measurements, and may include your author name. The reference maps, study names and original request stay out of the ZIP. |
| Playtest or comparison page | Check every picture, public label, start marker and message. Feedback is off by default. When you enable it under **Advanced**, testers return a file for you to review locally. |
| Report, screenshot or diagnostic map | Read through it first. Diagnostic maps can include custom rules, comments and the full map. Crop identifying details from screenshots. |

A GitHub issue can become public. Describe a problem with a new map, short steps or a generator seed when possible. Leave out keys, account information, game archives and maps you don’t have permission to share.

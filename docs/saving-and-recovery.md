# Save, recover or discard a project

[All guides](README.md) · [Find a command](commands.md) · [Map terms](terms.md)

- [Finish a field before saving](#finish-a-field-before-saving)
- [Work on alternatives](#work-on-alternatives)
- [Discard a test or delete autosaves](#discard-a-test-or-delete-autosaves)
- [After an interruption](#after-an-interruption)
- [Move to another computer](#move-to-another-computer)

Use the library while editing. Keep a portable project somewhere you can find it outside Atlas. Export a separate file for the game.

| Save | What you keep |
| --- | --- |
| <kbd>Ctrl+S</kbd> Local | The project in this Windows profile. A newer recovery draft can exist beside a manual save. Moving Atlas.exe does not move the library. |
| <kbd>Ctrl+Shift+S</kbd> Project | A portable `.atlas` file with the current map, original comparison map and project details such as notes, saved paths, regions and layer settings. Keep the matching game installation or art pack available. |
| <kbd>Ctrl+Alt+S</kbd> Snapshot | A named local version for comparing or restoring. Take one before reshaping the whole map. Snapshots stay in the library. |
| <kbd>Ctrl+Alt+B</kbd> Backup | A ZIP of selected projects or the library. Include versions and drafts if you want them. Keep a copy on another drive. |
| <kbd>Ctrl+E</kbd> Export | A new game file, package or selected output. Use a fresh name. A game map does not carry Atlas’s editing history. |

![Atlas project selected in the Export dialog with a file name and project contents](images/Project.jpg)

Check the `.atlas` extension and choose **Save project…**. Keep this copy when you send players a game file.

## Finish a field before saving

You can press <kbd>Ctrl+S</kbd> while typing a map title. Finish any text composition first. If a field can’t be saved, correct the marked text or press <kbd>Esc</kbd> in that field to revert it. If you left the panel, press <kbd>Ctrl+H</kbd> and review the unsaved text before using **Discard text…**.

A named snapshot preserves a point in history. Press <kbd>Ctrl+S</kbd> to save the current map too. If two windows open the same revision, the first window to save or take a snapshot keeps that project. Atlas puts conflicting changes from the other window in a separate project. Compare the copies in your library before continuing. Close older versions of Atlas before editing in a newer one.

## Work on alternatives

<kbd>Ctrl+Shift+D</kbd> duplicates the current map and its notes in another tab. Each tab keeps a separate camera and undo history. Use <kbd>Ctrl+Page Up</kbd> and <kbd>Ctrl+Page Down</kbd> to switch. <kbd>Ctrl+D</kbd> reviews changes between matching maps. <kbd>C</kbd> compares with the original. Choose **Before & after** for a split or side-by-side comparison.

<kbd>Ctrl+H</kbd> opens History. **Undo** and **Redo** move through edits. **Versions** can compare a named snapshot against today’s map. Restoring creates a proposal to inspect before applying. Save a bookmark to return to the same camera position.

## Discard a test or delete autosaves

1. To throw away an experiment in the editor, press <kbd>Ctrl+W</kbd>, choose **Discard…** and confirm **Discard & close**. This removes that map’s autosave and earlier automatic drafts. You can still open its last manual save or named snapshots. If you never saved, the map can disappear entirely.
2. To resume another day, choose **Keep draft** with autosave enabled. To update your local project, choose **Save & close**.
3. Press <kbd>Ctrl+Home</kbd> for the library. Click **Autosaves**, search if needed, then choose **Delete autosaves…**. Review the thumbnails and uncheck anything you want to keep. Close any open tabs you plan to include. You can also check individual maps under **Organize → Autosaves**.
4. The trash button on a draft deletes its recovery copies. On a saved project it deletes the entire local project, including snapshots. Review the title and saved copies in the confirmation. **Archive** hides a project until you bring it back.

Deletion can’t be undone. Use **Organize → Back up library** first if you’re unsure. Project files, backups and game maps on disk stay intact. When you exit Atlas without saving, the separate option to delete autosaves starts off.

## After an interruption

1. Return to the library with <kbd>Ctrl+Home</kbd>. Check the newest draft and its time. With autosave enabled, Atlas saves after a pause and periodically during longer sessions.
2. Open **Versions** to check older saves and recovery drafts. If you find the right one, save a portable copy before trying further changes. For an interrupted <kbd>F2</kbd> path, look for **Resume drawing** in the inspector.
3. Use <kbd>Ctrl+Alt+H</kbd> for recent groups of tabs. Check which map and view you’re returning to. <kbd>Ctrl+Alt+Shift+S</kbd> saves all open maps locally.

If Autosave reports a temporary failure, Atlas retries. If it still fails, use **Retry** or save a portable project on a drive with space before closing. After an editor error, save each recoverable tab. A **Source + edits ZIP** holds material for manual recovery if a project can’t be written.

If an older project has more than 1,500 notes or 1,500 bookmarks, use **Save group…** and **Next** until you have every group. Each file contains the map and the indicated entries. Keep the original.

## Move to another computer

Use **Organize & back up**. On the new computer open the backup ZIP with <kbd>Ctrl+O</kbd>. Choose **Restore library** and select the projects to restore. Atlas creates new copies. Reconnect the game and any custom artwork. Open a project and check its versions before relying on the new library.

> [!TIP]
> **Solo projects stay simple.** Notes are for you. Player feedback is off by default. Optional feedback, editable-copy and file-exchange controls are under Advanced. Before sharing any file, inspect its map comments, author fields, scripts, labels and pictures. Keep your own full project.

---

[All guides](README.md) · [Export and playtest](export-and-playtest.md) · [Atlas home](../README.md)

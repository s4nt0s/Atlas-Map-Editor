# Mission logic and triggers

[All guides](README.md) · [Find a command](commands.md) · [Map terms](terms.md)

- [Set up the scenario](#set-up-the-scenario)
- [Show one objective](#show-one-objective)
- [Read the records](#read-the-records)
- [Find out why a spot is protected](#find-out-why-a-spot-is-protected)
- [Draw a patrol](#draw-a-patrol)
- [Reuse and advanced editing](#reuse-and-advanced-editing)

Begin with one objective and one visible result, such as revealing a destination. Verify that chain before adding reinforcements, patrols or a timer.

## Set up the scenario

Choose <kbd>Ctrl+Shift+N</kbd> for a new mission or work on a copy of an existing scenario. Check the profile, houses and owners. Pick an objective. Press <kbd>P</kbd> to place extra waypoints before referring to them in scripts.

![The Logic workspace over the streets of Four Corners with a marked junction and mission record categories on the right.](images/logic.webp)

Use the street junction as a landmark when checking positions on the map. Open the logic editor to follow the links between triggers, actions and teams.

## Show one objective

1. In Design, use Inspect to click the objective. Press <kbd>Ctrl+L</kbd> and choose **Triggers → New trigger**.
2. Choose **Reveal near waypoint** in Template. In Reveal target, choose a waypoint or use the selected cell to make one. Check the coordinates. A start is a valid target if you intend to show a player’s base.
3. Choose **Add trigger**. It runs once at the start. To wait for a condition, change **Events**. Check **Actions → Waypoint** and choose **Apply changes**. One Undo restores the previous logic and removes any waypoint added in this edit.

**Check full-map reveal timing** in Checks (<kbd>F8</kbd>) is an informational note. Revealing a whole battlefield during play can briefly pause the game, particularly on a large map. Keep **Reveal map** when that is the intended effect. For a single location, choose **Open logic**, change the action to **Reveal near waypoint** and choose the correct waypoint. Compare both versions on a test copy. Atlas never changes visibility scripts during [ore repair](troubleshooting.md#review-ore-when-scouting-causes-stutter).

## Read the records

Use <kbd>Ctrl+L</kbd>. In **Builder**, select an existing trigger or start a new one. Think of the event as “when” and the action as “then.” Tags attach a trigger to something on the map. A team defines the group and a script supplies its instructions.

![Builder with record types, the record list and an editing pane](images/Records.jpg)

Select a type, then a record. Review staged edits before using Apply changes. That session becomes an undoable map edit.

## Find out why a spot is protected

A cell tag connects a map position to a trigger. Moving or blocking the position can prevent a player from reaching an objective. When a terrain stroke skips one of these cells, press <kbd>F1</kbd>. **Inspect cell tag** opens its record. **Find on map** takes you to the cell. Use **Connections** to follow its tag to the trigger.

Choose **Flow**. Double-click a card to focus on its neighbors. **Trace to** follows a longer path. **Connect record** can stage a condition or action for a flag, waypoint, team or trigger. Return to Builder to confirm the fields. Use **Preview** for a timing check.

## Draw a patrol

1. Press <kbd>Ctrl+Alt+W</kbd>. Click waypoints in travel order. Drag a stop number to move it. Set Move or Patrol at each stop and choose whether the route loops. Check red legs for obstructions.
2. In **Script & team**, choose **Team** or **Arrival** for a timed trigger. Choose the house and group composition. Stage the script. Confirm which trigger activates it.
3. Review edits in Builder. Apply, run Checks and follow unresolved references. Test timing and movement in the target game or mod.

## Reuse and advanced editing

Open both maps in separate tabs. Use **Reuse** in the destination. Choose the source and the triggers or teams you need. Match houses, objects and waypoints. Check the fresh IDs and links before applying. Use **Map INI** for exact fields. Keep a clean original for mod-specific data.

<kbd>Ctrl+Alt+A</kbd> opens AI production rules. <kbd>Ctrl+Alt+U</kbd> opens mission text and translations. Review the target runtime’s scenario loading and text requirements. <kbd>F5</kbd> stages skirmish copies. A mission needs its own game or mod loading process.

---

[All guides](README.md) · [Export and playtest](export-and-playtest.md) · [Atlas home](../README.md)

# Check competitive balance

[All guides](README.md) · [Find a command](commands.md) · [Map terms](terms.md)

A field can look close on the map while a cliff or a broken bridge forces a long detour. Compare the route first, then the numbers.

## Read Balance

Press <kbd>Alt+3</kbd>. Choose an origin and destination. Click a start to set the origin or Shift-click another for the destination. Use the same income radius for the comparison. Increase **Minimum path width** and look for an alternative route. Try without bridges. Press <kbd>Y</kbd> to measure between two points.

![The Balance workspace shows two starting territories on Cedar Reach separated by a river. A white route uses the northern bridge.](images/balance.webp)

Trace the white line from the blue start to the red start. It bends toward the northern bridge on Cedar Reach. Try blocking that bridge in a simulation and compare the detour.

| Measure | How to interpret it |
| --- | --- |
| Travel | An estimated path through walkable cells. Diagonal moves count by length. The value is in cells. It excludes combat, queues and player reactions. Check travel with the right movement type. |
| Narrowest | A warning about confined cells on the route. Compare a wider route and watch units turn in game. |
| Income radius | Reachable deposits inside a path distance. A deposit can count for more than one player. Oil, regrowth and actual miner trips are separate. |
| Build space | Open buildable cells near a start. Check the clear square as well. A big total scattered around trees can still make a poor base. |
| Closest share | Value assigned to the nearest start. Ties can stay unassigned. Compare it with the overlapping radius totals. |

## Look at the first few trips

Press <kbd>Ctrl+Shift+B</kbd> for the **Competition report**. Check **Starts**, **Opening**, **Deposits & sites**, **Route matrix** and **Ownership**. Use **Tune economy** on a copy to test changes.

1. In **Opening** select **Peak lead**. Move the distance slider and see when each field first contributes.
2. Set a goal of 5,000 credits. **Mean trip** weights the first credits by path distance. Choose a **Reach goal** value to trace a path to the deposit that crosses the threshold.
3. With a compatible installation try **Shift density** within a field. Compare the revised curves. It keeps field totals and leaves shared or protected cells alone.

![Hazelwick opening comparison, with resource values plotted against travel distance](images/Opening.jpg)

In Hazelwick’s Survey estimates both players reach $36,825 within 16 cells. At 10.83 cells Player 2 reaches $14,700 while Player 1 reaches $12,700. Equal totals can hide an early advantage.

## Check a hotspot

Try **Race to a site** with <kbd>Ctrl+Alt+R</kbd> to compare access to a tech building. Right-click a location and choose **Range finder** or open it from Balance. Pick a sight or weapon range. **Add targets** compares up to eight points. **Find positions** shows origins in gold where the targets fit the distance limits.

Use **Clear, level ground** to check a footprint. **Try best margin** chooses a position away from the limits. Pin a range guide for the current tab or select the candidate cells. These distances don’t model every weapon, obstruction or unit behavior.

> [!WARNING]
> **Run the match from both sides.** Estimated paths, scenery collisions, bridges, tunnels, unit speeds and rules can behave differently in the game. Record first mining trips, the first engagement and how much room you have after your first buildings.

---

[All guides](README.md) · [Export and playtest](export-and-playtest.md) · [Atlas home](../README.md)

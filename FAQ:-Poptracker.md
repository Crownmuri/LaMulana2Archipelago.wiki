# Frequently Asked Questions

### How do I mark entrances?
1. Using the Entrances tab in the options popup: Left-click on the entrance (it will glow up) and then left-click on the exit to set the pairing.
2. Using the Map: Hover over the triangle/trapezoid, left-click on the hosted gray text (it will glow up), and then do the same for the exit.<br>
**Note**: if you find it hard to use the Map, you can scroll to zoom in.

### How about Soul Gates?
You can click on a Soul Gate's number icon to toggle it to a higher number (also available when hovering over a Soul Gate on the Map). When pairing a Soul Gate, the target Soul Gate will automatically match the Soul Gate number.

### Can entrances be marked automatically?
Currently, there are no plans to mark this automatically. Instead, there is a button that will reveal the whole entrance map (this would be similar to using Universal Tracker)

### Are entrances saved when connecting to AP?
While you may have a saved cache with entrance pairs, the AP connection itself doesn't keep track of which pairs you've tracked. Consider using the Export State function when playing Asyncs and juggling between Poptracker packs. Or use the Reveal Locations hint.

### How do I mark cursed chests?
Hover over a chest location, then click on the blue chest to make it show a Mulana Talisman (i.e. cursed logic is now appended).

### X was beatable but not in logic, why?
You may have been able to defeat a miniboss with a subweapon without having an ammo source. Subweapons require an ammo source from a shop before they are in logic. If you wish to visualize this on the Map, use the yellow "Out-Of-Logic Toggle" in the Settings menu.

### AP says the tracker is "hinting", why?
When you enter a shop, it auto-collects ammo checks. But in order for it to show you which items they are in the Shop Memo table, it's _**hinting you what items they are**_. Getting item information from the datapackage in this way requires using the tag HintGame.

### Are Guardians tracked?
They are not AP checks, but the mod does send out some data that the PopTracker can read and interpret Guardian kills (it tracks the transition from the Guardian arena back to the main field). This way you don't need to track bosses for Soul Gate accessibility manually.

### Are minibosses tracked?
On the individual maps they have their own markers but those are not automatically set. However, there is no need to manually track them for logic; similar to the APWorld, the poptracker pack automatically considers them as beaten when calculating accessibility. May remove the markers in a future update.

### What is the Reference sheet about?
It shows the following:
- All Mantra combinations that are available within the game, mostly ordered by which mantra is used first
- All Software combinations that are available within the game, ordered by similar pairs
- The timers for the False Gates in Eternal Prison that warp you to different areas. This is in logic; important to know for Entrance Randomizer!
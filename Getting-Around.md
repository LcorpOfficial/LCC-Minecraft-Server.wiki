# Navigation Commands

* Note: commands with `<>` are optional and can be replaced with any argument from the same row. 

## Homes & Claims Commands

* Note: For setting homes, you can have more than one. Be sure to name them! Claims Expire after 60 days of inactivity.

| Command | Summary | Arguments |
|-|-|-|
| `/sethome <args>` | Sets a home to your current location. Setting a home with the same name as an existing one will overwrite the old one. |name|
| `/home <args>` | Teleports you to the specified home. |hand, name|
| `/delhome <args>` | Deletes the specified home. |hand, name|


## Player Warp Commands

* Note: For creating your warps, you must set a category, icon, and description. Player Warps Expire after 60 days of inactivity.

| Command | Summary | Arguments |
|-|-|-|
| `/pw` | Opens the Warps Menu. Adding a category will open the menu to that category, but is optional. ||
| `/pw <warpname>` | Directly teleports to the specified warp.|Warp Name|
| `/pw set <args>` | Creates a Warp at your current location. Warp names cannot have spaces but does support color codes.|Warp Name|
| `/pw category <warpname> <args>` | Sets the category for the specified Warp. |cities, farms, houses, other, shops|
| `/pw icon <args> <warpname>` | Sets the icon for the specified Warp from the item in your hand. |set, remove|
| `/pw desc <args> <warpname> <description>` | Sets the description for the specified Warp. Supports spaces and color codes. |set, remove|
| `/pw lock <warpname>` | Sets the warp as private and cannot be seen by other players. ||
| `/pw whitelist <args> <warpname> <playername>` | Whitelists specific players to be able to use the warp. |set, remove, list|
| `/pw remove <args>` | Removes the Specified Warp. |Warp Name|


## Claiming Commands


| Command | Summary | Arguments |
|-|-|-|
| `/kit claims` | Recieve a stick and golden shovel to claim with. ||
| `/buyclaimblocks <args>` | Purchase claim blocks ($10 each) |#|
| `/sellclaimblocks <args>` | sell back claim blocks ($10 each) |#|
| `/subdivideclaims` | Switch to Subdivision mode to make a smaller claim inside a top-level claim. ||
| `/trust <name>` | Allow building and total access to your claim |Player Name/all|
| `/containertrust <name>` | Allow access to containers to your claim |Player Name/all|
| `/accesstrust <name>` | Allow access to lecterns and trapdoors in your claim |Player Name/all|
| `/permissiontrust <name>` | Allow others to run /trust, /containertrust, accesstrust in your claim |Player Name/all|
| `/claimdisplayname <name>` | Sets the claim name to be displayed on the sidebar ingame ||
| `/cuboid` | Sets claim editor to 3 dimentional editing. ||
| `/basicclaims` | Sets claim to basic mode. Cannot make Subdivisions within this mode.||
| `/gd claim transfer` | Allows transfer of a claim from one person to another. ||
| `/gd help` | Shows all commands involving GriefDefender. ||

## Real Estate Commands


| Command | Summary | Arguments |
|-|-|-|
| `/re info` | Get info on the rentable/buyable claim you are in. ||
| `/re list` | Get a list of all available rentable/buyable claims. ||
| `/re exitoffer <args>` | Create or accept/deny an offer to vacate the claim. If creating, specify a price. |accept, refuse, cancel, create|

## Discord Related Commands


| Command | Summary | Arguments |
|-|-|-|
| `/discord <args>` | Get the invite URL to the LCC Discord, check your linked status, or link your ingame ranks with the Discord roles. |link, unlink, linked|

## Quests


| Command | Summary | Arguments |
|-|-|-|
| `/journal` | Recieve your Quest Journal to check your progress or boss cooldowns. You can toss the Journal at any time and use the command to get it back. ||


## Misc


| Command | Summary | Arguments |
|-|-|-|
|`/wild`|Choose a Biome or have one chosen for you!||
| `/hat` | wear the item from your hand on your head ||
| `/help <page>` | Opens the Help menu. |gameplay, claims, economy, shops, warps, interaction, backpacks, quests, ranks||
| `/back` | Returns you to the last location you teleported from. Requires Member rank or higher. ||
| `/spellbook` | Gives you a Spellbook.  Right click the Spellbook in game for more help. ||
| `/ticket, /helpop, /report` | Sends a help request/helpop to the staff team. | message |
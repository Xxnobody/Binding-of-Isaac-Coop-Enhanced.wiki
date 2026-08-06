Here is every Command with its functions and options broken down. All commands start with 'coop' and each option requires a space in between. 

Some universal terms used by commands:

**<active_slot>**: Refers to a number between 0-3 that denotes the slot an active item or card/pill is using as a number. 0 and 1 are for active items and schoolbag items, or cards/pills. 2 and 3 are for pocket items and pocket items that are single use. Set to 0 for passive collectibles. ([See ActiveSlots](https://moddingofisaac.com/docs/rep/enums/ActiveSlot.html)).

**<item_id>**: Refers to a letter and number combination used to specify a collectible/trinket/card/pill id (i.e. c118, t39, etc). Collectibles (items) use the letter 'c' and a type ([See CollectibleTypes](https://moddingofisaac.com/docs/rep/enums/CollectibleType.html)). Trinkets use 't' and a type ([See TrinketTypes](https://moddingofisaac.com/docs/rep/enums/TrinketType.html)). Cards use the letter 'k' and a card id ([See Cards](https://moddingofisaac.com/docs/rep/enums/Card.html)). Pills use a 'p' and a pill color ([See PillColors](https://moddingofisaac.com/docs/rep/enums/PillColor.html)).

**<player_index>**: Refers to the index of a player (i.e. P1, P2, etc) as a number. Indexes can be gotten with the 'coop print players' command. Most of the time, omitting player index means it defaults to 1.

**<twin_index>**: Refers to the index of a player (i.e. Esau) as a number (starting at 1), and can be found under player index printout data. Omitting twin index means it defaults to player index.


## Main Commands

`coop print <print_type>`
Print data used by the mod and Commands. 
- **<print_type>**: Can be several options, most of which are for debug purposes. 'players' prints data related to every player character (including twins).
***

`coop name <config_type> <player_index> <player_name>`
Set a custom name for a module (e.g. HUD, Labels, etc).
- **<config_type>**: Can one of several options including 'global', 'treasure', 'labels', 'marks', or 'hud'.
- **<player_name>**: Can be any string of characters/numbers. Spaces and special characters are allowed.
***

`coopgiveitem <item_id> <player_index> <active_slot> <twin_index>`
Gives an item/trinket/card/pill to the chosen player index.
- Using 'coop giveitem' also works, but without autofill.
***

`coopremoveitem <item_id> <player_index> <active_slot> <drop_item> <twin_index>`
Removes an item/trinket/card/pill to the chosen player index.
- **<drop item>**: Can be set to 'true' or 'false'. Setting as true causes an item pedestal, trinket, card, or pill to spawn after removal.
- Using 'coop removeitem' also works, but without autofill.
***

`coop changeplayer <player_type> <player_index> <change_items> <twin_index>`
Change characters instantly, like using The Clicker with no down sides. 
- **<player_type>**: Refers to a type of a character (i.e. Isaac, Cain, etc) as a number. ([See PlayerTypes](https://moddingofisaac.com/docs/rep/enums/PlayerType.html)).
- **<change_items>**: Can be set to 'true' or 'false'. Setting as false prevents starting items from being replaced with the new <player_type>'s.
- 'coop' can be omitted for this command.
***

`coop removeplayer <player_index> <twin_index>`
Removes players instantly without death. NOTE: Using player index 1 crashes the game.
- 'coop' can be omitted for this command.
***

`coop controller <player_index> <controller_index> <twin_index>`
Change the controller index of the designated player. This can allow for one player to control multiple other players like twins.
- **<controller_index>**: A number (starting at 0).
- 'coop' can be omitted for this command.
***

`coop kill <player_index> <twin_index>`
Kill the specified player.
- 'coop' can be omitted for this command.
***

`coop health <player_index> <health_type> <health_amount> <twin_index>`
Modify the health of a player.
- **<health_type>**: The type of heart(s) you want to add/remove from a player as a number. Send `health types` to get a list of health types available.
- **<health_amount>**: The amount of hearts to modify as a number. 1 will give a full heart, 0.5 will give half a heart (if the <health_type> can be halved). Using negative numbers will remove that many instead (this doesn't cause damage).
- 'coop' can be omitted for this command.
***

`coop revive <player_index> <revive_cost> <reviver_index>`
Revives dead players instantly.
- **<revive_cost>**: Setting a revive cost only revives the player if you have enough money, and removes that amount of money. Setting this negative costs Red Heart Containers of another player starting with P1 or from the <reviver_index> instead.
- 'coop' can be omitted for this command.


## Config Commands
Nearly every configurable option for Co-op Enhanced and it's modules can be edited or viewed via a command such as `coop config` or `coop hud config`. This is done through a recursive search of all config paths and comes with an autofill presentation as well. Showing config options under the 'coop' command can be enabled/disabled using the command `coop commands config (true/false)`. When typing a config command, autofill will list available config options and the type of variable it uses. It is recommended to use Mod Config Menu instead of commands for config options, only using commands if something is broken. To view a config option's setting, simply send the command without a value. (i.e. 'coop config modules CoopHUD' - prints a boolean (true/false))

Sending 'reset' after a module config (i.e. 'coop hud config reset') will completely reset that module's config back to it's default values. Sending 'reset' instead of a variable for a config option does the same for that option only (i.e. 'coop config modules CoopHUD reset' sets the value to true).

The different types of variables are as follows:
 - **Boolean**: Can be either 'true' or 'false'.
 - **Number**: Can be any number without characters.
 - **String**: Can be any combination of numbers and characters without spaces (' ').
 - **Vector**: Can be two whole integer numbers separated by a space (' ').

## Module Commands
Every module can have it's own specific sub-commands beyond just config. Here is a quick list of every module command available.

Available module commands: `coop extras`, `coop hud`, `coop labels`, `coop marks`, `coop treasure`, `coop fixes`.

`coop fixes backup saves <player_index>`
Saves a player backup used by the rejoin fix. 
***

`coop fixes backup load <player_index> <level_stage>`
Loads a player backup used by the rejoin fix. 
- **<level_stage>**: Set the floor to load the backup from as a number ([See LevelStage](https://moddingofisaac.com/docs/rep/enums/LevelStage.html)).
***

`coop hud cache`
Clears the HUD cache of data, and forces a refresh. Useful if stale data is somehow stuck to the screen.
***
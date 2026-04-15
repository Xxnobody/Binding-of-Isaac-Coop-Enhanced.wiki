Here is every Command with its functions and options broken down. All commands start with 'coop' and each option requires a space in between. 

Some universal terms used by commands:

**<active_slot>**: Refers to a number between 0-3 that denotes the slot an active item or card/pill is using as a number. 0 and 1 are for active items and schoolbag items, or cards/pills. 2 and 3 are for pocket items and pocket items that are single use. Set to 0 for passive collectibles. ([See ActiveSlots](https://moddingofisaac.com/docs/rep/enums/ActiveSlot.html)).

**<item_id>**: Refers to a letter and number used to specify a collectible/trinket/card/pill id (i.e. c118, t39, etc). Collectibles (items) use the letter 'c' and a type ([See CollectibleTypes](https://moddingofisaac.com/docs/rep/enums/CollectibleType.html)). Trinkets use 't' and a type ([See TrinketTypes](https://moddingofisaac.com/docs/rep/enums/TrinketType.html)). Cards use the letter 'k' and a card id ([See Cards](https://moddingofisaac.com/docs/rep/enums/Card.html)). Pills use a 'p' and a pill color ([See PillColors](https://moddingofisaac.com/docs/rep/enums/PillColor.html)).

**<player_index>**: Refers to the index of a player (i.e. P1, P2, etc) as a number. Indexes can be gotten with the 'coop print players' command. Most of the time, omitting player index means it defaults to P1.
**<twin_index>**: Refers to the index of a player (i.e. Esau) as a number, and can be found under player index printout data. Omitting twin index means it defaults to player index.


## Main Commands

`coop print <print_type>`
Print data used by the mod and Commands. 
- **<print_type>**: Can be several options, most of which are for debug purposes. 'players' prints data related to every player character (including twins).
***

`coopgiveitem <item_id> <player_index> <active_slot> <use_twin> <twin_index>`
Gives an item/trinket/card/pill to the chosen player index.
- **<use_twin>**: Can be set as 'true' or 'false'. Setting to true gives the item to a twin instead (i.e. Esau).
- **<twin_index>**: If <use_twin> is set to 'true', this number (starting at 1) denotes which twin is given the item.
- Using 'coop giveitem' also works, but without autofill.
***

`coopremoveitem <item_id> <player_index> <active_slot> <drop_item> <twin_index>`
Removes an item/trinket/card/pill to the chosen player index.
- Setting drop item to true causes an item pedestal, trinket, card, or pill to spawn after removal.
- **<use_twin>**: Can be set as 'true' or 'false'. 
- **<twin_index>**: Setting this to a number (starting at 1) denotes which twin has the item removed instead.
- Using 'coop removeitem' also works, but without autofill.
***

`coop changeplayer <player_type> <player_index>`
Change characters instantly, like using The Clicker with no down sides. 
- **<player_type>**: Refers to a type of a character (i.e. Isaac, Cain, etc) as a number. ([See here for values](https://moddingofisaac.com/docs/rep/enums/PlayerType.html)).
- 'coop' can be omitted for this command.
***

`coop removeplayer <player_index>`
Removes players instantly without death. NOTE: Using player index 1 crashes the game.
- 'coop' can be omitted for this command.
***

`coop health <player_index> <health_type> <health_amount>`
Modify the health of a player.
- **<health_type>**: The type of heart(s) you want to add/remove from a player as a number. Send `health types` to get a list of health types available.
- **<health_amount>**: The amount of hearts to modify as a number. 1 will give a full heart, 0.5 will give half a heart (if the <health_type> can be halved). Using negative numbers will remove that many instead (this doesn't cause damage).
- 'coop' can be omitted for this command.
***

`coop revive <player_index> <revive_cost> <reviver_index>`
Revives dead players instantly.
- **<revive_cost>**: Setting a revive cost only revives the player if you have enough money, and removes that amount of money. Setting this negative costs Red Heart Containers of another player starting with P1 or from the <reviver_index> instead.
- 'coop' can be omitted for this command.
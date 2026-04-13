Here is every Command with its functions and options broken down. All commands start with 'coop' and each option requires a space in between. 

Some universal terms used by commands:

**<active_slot>**: Refers to a number between 0-3 that denotes the slot an active item or card/pill is using as a number. 0 and 1 are for active items and schoolbag items, or cards/pills. 2 and 3 are for pocket items and pocket items that are single use. Set to 0 for passive collectibles. ([See here](https://moddingofisaac.com/docs/rep/enums/ActiveSlot.html)).

**<item_id>**: Refers to a letter and number used to specify a collectible/trinket/card/pill id (i.e. c118, t39, etc). Collectibles use the letter 'c' and a type ([See here](https://moddingofisaac.com/docs/rep/enums/CollectibleType.html)). Trinkets use 't' and a type ([See here](https://moddingofisaac.com/docs/rep/enums/TrinketType.html)). Cards use the letter 'k' and a card id ([See here](https://moddingofisaac.com/docs/rep/enums/Card.html)). Pills use a 'p' and a pill color ([See here](https://moddingofisaac.com/docs/rep/enums/PillColor.html)).

**<player_index>**: Refers to the index of a player (i.e. P1, P2, etc) as a number. Indexes can be gotten with the 'coop print' command. Most of the time, omitting player index means it defaults to P1.

**<player_type>**: Refers to the type of a player (i.e. Isaac, Cain, etc) as a number. ([See here](https://moddingofisaac.com/docs/rep/enums/PlayerType.html)).


## Main Commands

#### coop players <print> <all/main>
- Print player data used by the mod and Commands. all prints every character including twins (e.g. Esau).

#### coop players <name> <player_index> <player_name>
- Set the Global name used by modules for Custom Player Name. 

#### coopgiveitem <item_id> <player_index> <active_slot> <use_twin>
- Gives an item/trinket/card/pill to the chosen player index.
- Setting use twin to true gives the item to a twin (i.e. Esau).
- Using coop giveitem also works, but without autofill.

#### coopremoveitem <item_id> <player_index> <active_slot> <drop_item> <use_twin>
- Removes an item/trinket/card/pill to the chosen player index.
- Setting drop item to true causes an item pedestal, trinket, card, or pill to spawn after removal.
- Setting use twin to true gives the item to a twin (i.e. Esau).
- Using coop removeitem also works, but without autofill.

#### coop changeplayer <player_type> <player_index>
- Change characters near instantly. 
- 'coop' can be omitted for this command.

#### coop removeplayer <player_index>
- Removes characters near instantly.
- Entering Player index 1 crashes the game.
- 'coop' can be omitted for this command.

#### coop health <player_index> <health_type> <health_amount>
- Modify the health of a player.
- The type of heart(s) you want to add/remove from a player. Send 'health types' to get a list of health types available.
- The amount of hearts to modify as a number. 1 will give 1 heart, 0.5 will give half a heart (if a heart can be halved). Using negative numbers will remove that many instead (doesn't cause damage).
- 'coop' can be omitted for this command.

#### coop revive <player_index> <revive_cost> <reviver_index>
- Revives dead characters near instantly.
- Adding a revive cost only revives the player if you have enough money. Setting this negative costs Red Heart Containers of another player starting with P1 or from the <reviver_index> instead.
- 'coop' can be omitted for this command.
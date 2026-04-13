Here is every Command with its functions and options broken down. All commands start with 'coop' and each option requires a space in between. 

Some universal terms used by commands:

**<active_slot>**: Refers to a number between 0-3 that denotes the slot an active item or card/pill is using as a number. 0/1 are for active items and schoolbag items, or cards/pills. 2/3 are for pocket items and pocket items that are single use. Set to 0 for passive collectibles. See here for Values (https://moddingofisaac.com/docs/rep/enums/ActiveSlot.html).

**<item_id>**: Refers to a letter and number used to specify a collectible/trinket/card/pill id (i.e. c118, t39, etc). Collectibles use the letter 'c' and a type (https://moddingofisaac.com/docs/rep/enums/CollectibleType.html). Trinkets use 't' and a type (https://moddingofisaac.com/docs/rep/enums/TrinketType.html). Cards use the letter 'k' and a card id (https://moddingofisaac.com/docs/rep/enums/Card.html). Pills use a 'p' and a pill color (https://moddingofisaac.com/docs/rep/enums/PillColor.html).

**<player_index>**: Refers to the index of a player (i.e. P1, P2, etc) as a number. Indexes can be gotten with the 'coop print' command. Most of the time, omitting player index means it defaults to P1.

**<player_type>**: Refers to the type of a player (i.e. Isaac, Cain, etc) as a number. See here for Values (https://moddingofisaac.com/docs/rep/enums/PlayerType.html).


## Main Commands

#### coop players <print> <all/main>
- Print player data used by the mod and Commands. all prints every character including twins (e.g. Esau).

#### coop players <name> <player_index> <player_name>
- Set the Global name used by modules for Custom Player Name. 

#### coop changeplayer <player_type> <player_index>
- Change characters near instantly. 
- 'coop' can be omitted for this command.

#### coop removeplayer <player_index>
- Removes characters near instantly.
- Entering Player index 1 crashes the game.
- 'coop' can be omitted for this command.

#### coop revive <player_index> <revive_cost> <reviver_index>
- Revives dead characters near instantly.
- Adding a revive cost only revives the player if you have enough money. Setting this negative costs Red Heart Containers of another player starting with P1 or from the <reviver_index> instead.
- 'coop' can be omitted for this command.

#### coopgiveitem or (coop giveitem) <item_id> <player_index> <active_slot> <use_twin>
- Gives an item/trinket/card/pill to the chosen player index.
- Setting use twin to true gives the item to a twin (i.e. Esau).

### coopremoveitem or (coop removeitem) <item_id> <player_index> <active_slot> <drop_item> <use_twin>
- Removes an item/trinket/card/pill to the chosen player index.
- Setting drop item to true causes an item pedestal, trinket, card, or pill to spawn after removal.
- Setting use twin to true gives the item to a twin (i.e. Esau).
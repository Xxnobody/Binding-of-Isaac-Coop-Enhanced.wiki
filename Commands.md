Here is every Command with its functions and options broken down. All commands start with 'coop' and each option requires a space in between. 

Some universal terms used by commands:

<player_index>: Refers to the index of a player (i.e. P1, P2, etc). Indexes can be gotten with the 'coop print' command. Most of the time, omitting player index means it defaults to P1.
<player_type>: Refers to the type of a player (i.e. Isaac, Cain, etc). See here for Values (https://moddingofisaac.com/docs/rep/enums/PlayerType.html).

## Main Commands

### coop players <print> <all/main>
- Print player data used by the mod and Commands. all prints every character including twins (e.g. Esau).

### coop players <name> <player_index> <player_name>
- Set the Global name used by modules for Custom Player Name. 

### coop changeplayer <player_type> <player_index>
- Change characters near instantly. 
- 'coop' can be omitted for this command.

### coop removeplayer <player_index>
- Removes characters near instantly.
- Entering Player index 1 crashes the game.
- 'coop' can be omitted for this command.

### coop revive <player_index> <revive_cost> <reviver_index>
- Revives dead characters near instantly.
- Adding a revive cost only revives the player if you have enough money. Setting this negative costs Red Heart Containers of another player starting with P1 or from the <reviver_index> instead.
- 'coop' can be omitted for this command.
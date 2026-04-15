There are several APIs in Co-op Enhanced that mods can take advantage of and hook into. Almost all data and functions in the mod are available to modders, but here is a list containing all functions and callbacks specifically made for that purpose.

## Co-op HUD
To begin, a lot of incompatibilities with the Co-op Enhanced HUD can stem from the fact that it is required to hide the vanilla HUD for rendering. If your mod checks if the HUD is visible with 'Game():GetHUD():IsVisible()' or similar, then there will be issues with rendering. To fix this, simply add an additional check of 'CoopEnhanced.CoopHUD.IsVisible()'.

### Functions

`CoopEnhanced.CoopHUD.getDataFromIndex(player_index)`

Returns HUD player data table for the player using the specified player_index.
***

`CoopEnhanced.CoopHUD.getDataFromController(controller_index)`

Returns HUD player data table for the Main player using the specified controller_index.
***

`CoopEnhanced.CoopHUD.getDataFromEntity(player_entity)`

Returns HUD player data table for the player using the specified EntityPlayer.
***

`CoopEnhanced.CoopHUD.IsPlayerJoining()`

Returns a boolean if a player has the Co-op Character select menu open.
***

`CoopEnhanced.CoopHUD.getJoiningByController(controller_index)`

Returns a table containing joining data for the player with the specified controller_index, or nil if no one is found. Table includes {Index = Number, Controller = Number, Selected = Number}
***

`CoopEnhanced.CoopHUD.createBanner(name, description, banner_type, display_bottom_paper)`

Display a banner on the HUD, only use if you want to display a banner streak *only* on the Coop HUD, otherwise the HUD will automatically get Banner data. banner_type enums can be found in the Enums tab. display_bottom_paper can be 'true'/'false', and sets if the bottom paper (like for curses) is displayed.
***

### Callbacks
`Callbacks.HUD_PLAYER_INIT` (player_index, player_data)
- Fires once when a player is first initialized.
***

`Callbacks.HUD_PRE_COOP_MENU_RENDER` (joining_data, unlocked_characters)
- Fires every frame before rendering a Coop player select menu. 
***

`Callbacks.HUD_PRE_PLAYER_RENDER` (player_index, player_data)
- Fires every frame before any other rendering/updating is performed. 
***

`Callbacks.HUD_POST_PLAYER_RENDER` (player_index, player_data)
- Fires every frame after all rendering/updates have finished.
***

`Callbacks.HUD_PRE_STATS_RENDER` (player_index, stats_data)
- Fires every frame before stats are rendered for the player. This also includes deal chances.
***

`Callbacks.HUD_PRE_ACTIVE_RENDER` (player_index, active_data)
- Fires every frame before rendering active items.
***

`Callbacks.HUD_PRE_POCKET_RENDER` (player_index, pocket_data)
- Fires every frame before rendering pocket items.
***

`Callbacks.HUD_PRE_TRINKET_RENDER` (player_index, trinket_data)
- Fires every frame before rendering trinket items.
***

`Callbacks.HUD_PRE_INVENTORY_RENDER` (player_index, inventory_data)
- Fires every frame before rendering crafting and special inventories.
***

`Callbacks.HUD_PRE_PASSIVE_RENDER` (player_index, passive_data)
- Fires every frame before rendering passive items.
***

`Callbacks.HUD_PRE_LABEL_RENDER` (player_index, label_data)
- Fires every frame before rendering names/heads.
***

`Callbacks.HUD_PRE_HEALTH_RENDER` (player_index, health_data)
- Fires every frame before rendering the health bar.
***

`Callbacks.HUD_PRE_MISC_RENDER` (misc_data)
- Fires every frame before rendering misc elements (i.e. Coins, Difficulty, Waves, etc).
***

`Callbacks.HUD_PRE_BANNER_RENDER` (banner_data)
- Fires every frame before rendering a banner. If data is inserted in the correct table format a banner will then render.
***

`Callbacks.HUD_PRE_TIMER_RENDER` (timer_data)
- Fires every frame before the timer is rendered.
***

`Callbacks.HUD_POST_STATS_UPDATE` (player_index, stats_data)
- Fires when stats data is refreshed (tied to refresh rate).
***

`Callbacks.HUD_POST_ACTIVE_UPDATE` (player_index, active_data)
- Fires when active data is refreshed (tied to refresh rate).
***

`Callbacks.HUD_POST_POCKET_UPDATE` (player_index, pocket_data)
- Fires when pocket data is refreshed (tied to refresh rate).
***

`Callbacks.HUD_POST_TRINKET_UPDATE` (player_index, trinket_data)
- Fires when trinket data is refreshed (tied to refresh rate).
***

`Callbacks.HUD_POST_INVENTORY_UPDATE` (player_index, inventory_data)
- Fires when crafting and special inventory data is refreshed (tied to refresh rate).
***

`Callbacks.HUD_POST_PASSIVE_UPDATE` (player_index, passive_data)
- Fires when passive data is refreshed (tied to refresh rate).
***

`Callbacks.HUD_POST_LABEL_UPDATE` (player_index, label_data)
- Fires when label data is refreshed (tied to refresh rate).
***

`Callbacks.HUD_POST_HEALTH_UPDATE` (player_index, health_data)
- Fires when health data is refreshed (tied to refresh rate).
***

`Callbacks.HUD_POST_MISC_UPDATE` (misc_data)
- Fires when misc data is refreshed (tied to refresh rate).
***

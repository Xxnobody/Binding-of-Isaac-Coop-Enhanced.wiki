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

`Callbacks.HUD_PRE_PLAYER_RENDER`
`Callbacks.HUD_POST_PLAYER_RENDER`
`Callbacks.HUD_PRE_STATS_RENDER`
`Callbacks.HUD_PRE_ACTIVE_RENDER`
`Callbacks.HUD_PRE_POCKET_RENDER`
`Callbacks.HUD_PRE_TRINKET_RENDER`
`Callbacks.HUD_PRE_INVENTORY_RENDER`
`Callbacks.HUD_PRE_PASSIVE_RENDER`
`Callbacks.HUD_PRE_LABEL_RENDER`
`Callbacks.HUD_PRE_HEALTH_RENDER`
`Callbacks.HUD_PRE_MISC_RENDER`
`Callbacks.HUD_PRE_BANNER_RENDER`
`Callbacks.HUD_PRE_TIMER_RENDER`
`Callbacks.HUD_POST_STATS_UPDATE`
`Callbacks.HUD_POST_ACTIVE_UPDATE`
`Callbacks.HUD_POST_POCKET_UPDATE`
`Callbacks.HUD_POST_TRINKET_UPDATE`
`Callbacks.HUD_POST_INVENTORY_UPDATE`
`Callbacks.HUD_POST_PASSIVE_UPDATE`
`Callbacks.HUD_POST_LABEL_UPDATE`
`Callbacks.HUD_POST_HEALTH_UPDATE`
`Callbacks.HUD_POST_MISC_UPDATE`
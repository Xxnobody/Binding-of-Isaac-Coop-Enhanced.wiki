There are several APIs in Co-op Enhanced that mods can take advantage of and hook into. Almost all data and functions in the mod are available to modders, but here is a list containing all functions and callbacks specifically made for that purpose. All of these functions an callbacks can be found under the 'CoopEnhanced' mod global name.

## Co-op Enhanced

## Character Select Functions
There are a few functions to get data for Joining players (Players cycling the Co-op Select menu) that the mod gives you access to.

`CoopEnhanced.GetJoiningTotal()`

Returns a number equal to the amount of players with the Co-op Character select menu open.
***

`CoopEnhanced.IsPlayerJoining()`

Returns a boolean if a player has the Co-op Character select menu open.
***

`CoopEnhanced.GetJoiningByController(controller_index)`

Returns a table containing joining data for the player with the specified controller_index, or nil if no one is found. Table includes {Index = Number, Controller = Number, Selected = Number, Character = CharacterData}
***

`CoopEnhanced.RemoveJoiningByController(controller_index)`

Removes a joining player from the mod's data by using a controller_index. (Does not close the Coop menu).
***

### Utility Functions
`Utils.GetScreenDimensions()`

Returns a table containing three variables. {Min (Vector), Max (Vector), Center (Vector)}
*** 

`Utils.encodeData(data)`

Encodes data into a json string, but works with Vectors and layered tables.
***

`Utils.decodeData(data)`

Decodes data from a json string back into tables.
***

`Utils.GetLocalizedString(category, input, language)`

Localizes a text entry based on category and language.
- Category can be any of the XML categories as a string (case sensitive) [See Categories](https://moddingofisaac.com/docs/rep/xml/XMLFiledocumentation.html)
- Input is a string to be localized. If input does not have '#' as the first character it will attempt to format the input instead.
- Language is a number. [See Language](https://repentogon.com/enums/Language.html)
***

`Utils.clampFlow(min, max, val, step)`

clampOVERFlow or clampUNDERFlow. Takes a minimum and maximum value and changes the val by the step amount, flowing to the opposite end whenever the min/max is reached. (e.g. clampFlow(1, 3, 2, 2) returns 2, clampFlow(-2, 3, 3, 1) returns -2, etc)
***

`Utils.getTableIndex(tbl, val)`

Returns the number index of a table entry or 0 if none is found.
***

`Utils.MergeTables(default, new_data, use_nil)`

Merges two tables. Overwrites data in the default table with new_data if the types are the same, otherwise default is used for that data point. When use_nil is set to true, it will also iterate the new data and add any values not in default.
***

`Utils.ShiftTable(tbl,step)`

Shifts numbered "array" tables by the step amount. 
***

`Utils.Clone(obj)`

Deep Clones a table and its values so that the original isn't edited later.
***

`Utils.CloneSprite(sprite,sprite_data)`

Deep Clones a sprite and its values so that the original isn't edited later.
- sprite_data is a SpriteData table and overwrites any of the Sprite values.
***

`Utils.Stringify(var)`

Converts any table/vector/sprite into a string for printing and saving.
***

### Game Functions

`Utils.IsPauseMenuOpen()` `Utils.IsMCMenuOpen()` `Utils.IsDSSMenuOpen()`

Checks if pause menu(s) are open. MCMenu = ModConfigMenu. DSSMenu = DeadSeaScrollsMenu.
***

`Utils.GetHealthTypes()`

Returns a table array of every health type available through CustomHealthAPI or Vanilla if CHAPI isn't found.
***

### Color Functions

`Utils.ColorOpacity(color,opacity)`

Returns the same Color object with the new opacity.
***

`Utils.FontOpacity(kcolor,opacity)`

Returns the same KColor object with the new opacity.
***

`Utils.ColorBrighthness(color,brightness)`

Returns a new Color object with each color multiplied by brightness.
***

`Utils.ColorShift(color,shift)`

Returns a new Color object with each RGB shifted using clampFlow.
***

`Utils.ConvertColorToColorize(color,opacity,brightness,saturation)`

Returns a new Color with a Colorize trait.
***

`Utils.ConvertColorToTable(color,opacity)`

Returns a table array containing each color and opacity.
***

`Utils.ConvertColorToFont(color,opacity)`

Returns a new KColor object using the color and opacity.
***

`Utils.ConvertFontToColor(kcolor,opacity)`

Returns a new Color object using the kcolor and opacity.
***

`Utils.GetColorByName(color_name)`

Returns a Coop Enhanced Color object based on the entered name (case insensitive).
***

`Utils.GetColorIndexByName(color_name)`

Returns an index that can be used to get a Coop Enhanced Color table based on the entered name (case insensitive).
***

### Player Manager Functions
Functions that are identical to REPENTOGON's functions but for non-REPENTOGON installations so that certain things are universal.

`Utils.GetPlayers()`

Returns a table containing every EntityPlayer in the game.
***

`Utils.AnyoneIsPlayerType(player_type)`

Returns true if any player is of the entered type.
***

`Utils.AnyoneIsNotPlayerType(player_type)`

Returns true if any player is not of the entered type.
***

`Utils.AnyoneHasCollectible(collectible_type)`

Returns true if any player has the entered collectible type.
***

`Utils.AnyoneHasTrinket(trinket_type)`

Returns true if any player has the entered trinkettype.
***

`Utils.FirstPlayerByType(player_type)`

Returns the first instance of a player of the entered type.
***

`Utils.FirstPlayerNotType(player_type)`

Returns the first instance of a player not of the entered type.
***

`Utils.GetNumCollectibles(collectible_type)`

Returns the total number of the collectible type owned by all players.
***

`Utils.CanStartTrueCoop()`

Returns true if other players can select other Isaac characters.
***

`Utils.IsCoopPlay()`

Returns true if Co-op play has been started, either because there are two players playing or because the Character select wheel has been opened.
***

### Character Functions
`Utils.AddCharacter(player_name,player_type,achievement,hidden,tainted,parent,sprite)`
Adds a modded character to the Coop Enhanced CharacterData table. Required for several mod functions to work properly with modded characters. 
- player_name can be any string.
- player_type must be a number and the player_type the character uses.
- achievement is a number and is used to detect if the character is unlocked, (Can be set to a negative number to prevent the mod from detecting them normally, or set to nil to always be unlocked). 
- hidden can be true/false and sets whether the character shows up in any Character Select menus.
- tainted can be true/false and denotes whether the character is tainted.
- parent can be a number and links the characters as a twin/tainted to a player type.
- sprite can either be a Sprite object or a table containing SpriteData to build a sprite. Anything that render's head sprites will use this.
***

`Utils.EditCharacter(character_search,edits)`
Edit an existing CharacterData entry with another table. This recursively replaces data.
- Character_search can be a Name (string) or a PlayerType (number), and is used to dictate which character you are editing.
- Edits must use the same data structure as a CharacterData table.
***

`Utils.RemoveCharacter(character_search,remove_subcharacters)`
Use to remove a CharacterData entry.
- Character_search can be a Name (string) or a PlayerType (number), and is used to dictate which character you are editing.
- remove_subcharacters can be true/false and sets whether to search and remove any other characters that have this character as a parent.
***

`Utils.GetCharacterByType(player_type)`
Returns a CharacterData entry (or nil) using a player type.
***

`Utils.GetCharacterByName(player_name)`
Returns a CharacterData entry (or nil) using a player name (case sensitive).
***

`Utils.GetCharacterIndexByType(player_type)`
Returns a CharacterData entry index (or -1) using a player type.
***

`Utils.GetCharacterByName(player_name)`
Returns a CharacterData entry index (or -1) using a player name (case sensitive).
***

`Utils.getUnlockedCharacters(no_mods,no_random)`

Returns a table array of CharacterData(s). no_mods when true skips adding modded characters. no_random when true doesn't add the random character select at the end.
***

### Player Utilitites
`Utils.GetPlayerID(player_entity)`

Returns a Unique Identifier string of numbers based on a characters RNG set for the run. This number should theoretically not change during a run.
***

`Utils.GetPlayerID(player_id)`

Returns an EntityPlayer found by using the entered Unique Identifier string.
***

`Utils.GetMainPlayers()`

Returns an array table containing EntityPlayers who are not twins or sub-players. Returns an empty table if somehow there are no players.
***

`Utils.GetMainPlayerIndex(player_entity)`

Returns a player_index number based on the EntityPlayer. Twins will return their Main twin index. Returns 0 if not found.
***

`Utils.GetMainPlayerByIndex(player_index)`

Returns a main non-twin EntityPlayer based on player index (1-4). Twins will return their Main twin index. Returns nil if not found.
***

`Utils.GetMainTwin(player_entity)`

Returns the first twin of the player_entity as an EntityPlayer and the player_index. Returns nil and 0 if nothing is found.
***

`Utils.IsMainTwin(player_entity)`

Returns true if the player_entity is controlled by another character and shares a controller index.
***

`Utils.GetPlayerTwins(player_entity)`

Returns a table of twins controlled by the player_entity as EntityPlayers. Returns an empty table if nothing is found.
***

`Utils.GetMainPlayerByController(controller_index)`

Returns a non twin player using the provided controller_index. Returns nil and 0 if nothing is found.
***

`Utils.GetPlayerByController(controller_index)`

Returns an EntityPlayer using the provided controller_index. Returns an empty table if none are found.
***

`Utils.GetPlayersByController(controller_index)`

Returns a table containing EntityPlayers using the provided controller_index (includes twins). Returns an empty table if none are found.
***

`Utils.GetPlayerName(player_entity, player_index, name_type, custom_name, full_tainted)`

Returns a character's proper name based on entered values.
***

`Utils.GetHeadSprite(sprite, player_entity, player_type)`

Returns the same head sprite used for the Coop Character Select Wheel. Requires either an EntityPlayer or a PlayerType.
***

`Utils.GetPrice(player_entity,player_health,collectible_type,isDevil)`

Returns a Price number calculated using player_type, player_health, collectible_type, and isDevil sets whether it costs hearts or money. Auto-calculates Keeper prices, Blue Baby prices, and more.
- Player health is the number of red heart containers to base the price on. 1 unit equals 1 full heart.
***

`Utils.CanPayPrice(player_entity,price)`

Returns true if the character meets the prerequisite price provided. Price can be negative for devil heart cost.
***

`Utils.IsPlayerDying(player_entity)`

Returns true if player_entity is currently using the death animation.
***

### Player Type Functions
`Utils.IsPlayerType(entity)`

Returns true if entity is a player and of the entered player_type.
***

`Utils.IsBaby(player_entity)`

Returns true if the player_entity is a coop baby.
***

`Utils.IsIllusion(player_entity)`

Returns true if IllusionAPI is found and the player_entity is an illusory copy. IllusionAPI can be found in mods such as "Restored Hearts".
***

`Utils.IsTemporary(player_entity)`

Returns true if the player_entity is temporary. (e.g. Strawman, Illussion Copy, etc)
***

`Utils.HasTwin(player_type)`

Returns true if player_type normally has a twin.
***

`Utils.IsTwin(player_type)`

Returns true if player_type is normally a twin/sub-player.
***

`Utils.IsTainted(player_type)`

Returns true if the player_entity type is a tainted version.
***

`Utils.IsLost(player_type)`

Returns true if the player_entity type is The Lost or Tainted Lost.
***

`Utils.IsForgotten(player_type)`

Returns true if the player_entity type is The Forgotten.
***

`Utils.IsKeeper(player_type)`

Returns true if the player_entity type is The Keeper or Tainted Keeper.
***

`Utils.HasInventory(player_entity)`

Returns true if the player_entity type has a special/crafting inventory.
***

### Room Functions

`Utils.GetRoomID()`

Returns a string Room ID usable for room identification.
***

`Utils.FindGridsInRadius(position,radius,grid_type)`

Returns a table of EntityGrids in a radial circle around the provided position. Adding grid_type filters for only that specific GridEntityType.
***

`Utils.IsGridTypeRemovable(grid_type)`

Returns true if the specific GridEntityType isn't a permanent fixture.
***

`Utils.CheckGridIndex(room,grid_index)`

Returns true if the provided grid_index in the room is empty/free of entities.
***

`Utils.GetGridTile(grid_index)`

Returns a table array of the column and row of the provided grid_index. Usable with Repentagon's Room:GetGridIndexByTile().
***

`Utils.GetSafeSpawnEntity(spawn_pos)`

Returns an EntityNPC (Gaper) with no AI that is invisible. Useful for getting Pathfinder to locate paths.
***

`Utils.CheckSafeSpawnPosition(start_pos, target_pos)`

Returns true if the target_pos (Vector) is accessible to the start_pos (Vector) without flight or other items and has no entities blocking the way.
***

`Utils.GetSafeSpawnPosition(start_pos, target_pos, grid_steps)`

Returns a Vector with a safe position for spawning entities. grid_steps is a table consisting of 3 values: {X,Y,Initial}. This will check in a grid search pattern moving X step then Y step until the room edge is reached. Initial can be 1 or 2, where using 2 uses Y then X instead. Returns the start_pos if no safe_pos is found.
***

## Co-op HUD
To begin, a lot of incompatibilities with the Co-op Enhanced HUD can stem from the fact that it is required to hide the vanilla HUD for rendering. If your mod checks if the HUD is visible with 'Game():GetHUD():IsVisible()' or similar, then there will be issues with rendering. To fix this, simply add an additional check of 'CoopEnhanced.CoopHUD.IsVisible()'.

### Functions

`CoopHUD.getDataFromIndex(player_index)`

Returns HUD player data table for the player using the specified player_index.
***

`CoopHUD.getDataFromController(controller_index)`

Returns HUD player data table for the Main player using the specified controller_index.
***

`CoopHUD.getDataFromEntity(player_entity)`

Returns HUD player data table for the player using the specified EntityPlayer.
***

`CoopHUD.createBanner(name, description, banner_type, display_bottom_paper)`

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

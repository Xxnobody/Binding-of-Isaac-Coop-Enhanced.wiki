There are several APIs in Co-op Enhanced that mods can take advantage of and hook into. Almost all data and functions in the mod are available to modders, but here is a list containing all functions and callbacks specifically made for that purpose.

## Co-op HUD
To begin, a lot of incompatibilities with the Co-op Enhanced HUD can stem from the fact that it is required to hide the vanilla HUD for rendering. If your mod checks if the HUD is visible with 'Game():GetHUD():IsVisible()' or similar, then there will be issues with rendering. To fix this, simply add an additional check of 'CoopEnhanced.CoopHUD.IsVisible()'.

API Functions:

`CoopEnhanced.CoopHUD.createBanner(name, description, banner_type, display_bottom_paper)`
Display a banner on the HUD. banner_type enums can be found in the Enums tab. display_bottom_paper can be 'true'/'false', and sets if the bottom paper (like for curses) is displayed.

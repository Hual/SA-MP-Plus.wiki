### ToggleHUDComponentForPlayer(playerid, componentid, bool:toggle);
Enables or disables a HUD (Heads-on-Display) Component for a specific player.

**Parameters:**
* playerid : Player ID To enable/disable the HUD Component.
* componentid : The [HUD Component](https://github.com/KingHual/SA-MP-Plus/wiki/HUD_Components)
* bool:toggle : Boolean/Integer to toggle the HUD Component. (1/true to Enable, 0/false to Disable)

**Return Values:**
* Returns 0 if player doesn't exist.

**Example Usage :**
```pawn
public OnPlayerSpawn(playerid)
{
	ToggleHUDComponentForPlayer(playerid, HUD_COMPONENT_MINIMAP, false);
}
```

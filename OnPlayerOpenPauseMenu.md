# OnPlayerOpenPauseMenu
_Gets called when a player opens the <a href="https://github.com/KingHual/SA-MP-Plus/wiki/Images#pause-menu" target="_blank">pause menu</a>_

***

## Parameters

```pawn 
playerid
```
The player's id.


### Usage
```pawn

public OnPlayerOpenPauseMenu(playerid)
{
	new name[24], string[128];
	GetPlayerName(playerid, name, sizeof(name));

	format(string, sizeof(string), "%s went to the main menu", name);
	SendClientMessageToAll(-1, string);
}
```
**See also**

[TogglePauseMenuAbility](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePauseMenuAbility)

[IsPlayerInPauseMenu](https://github.com/KingHual/SA-MP-Plus/wiki/IsPlayerInPauseMenu)

_Callbacks_

[OnPlayerClosePauseMenu](https://github.com/KingHual/SA-MP-Plus/wiki/OnPlayerClosePauseMenu)

[OnPlayerEnterPauseSubmenu](https://github.com/KingHual/SA-MP-Plus/wiki/OnPlayerEnterPauseSubmenu)
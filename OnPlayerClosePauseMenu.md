# OnPlayerClosePauseMenu
_Gets called when a player closes the <a href="https://github.com/KingHual/SA-MP-Plus/wiki/Images#pause-menu" target="_blank">pause menu</a>_

***

## Parameters

```pawn 
playerid
```
The player's id.


### Usage
```pawn

public OnPlayerClosePauseMenu(playerid)
{
	SendClientMessage(playerid, -1, "Welcome back!");
}
```
**See also**

[TogglePauseMenuAbility](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePauseMenuAbility)

[IsPlayerInPauseMenu](https://github.com/KingHual/SA-MP-Plus/wiki/IsPlayerInPauseMenu)

_Callbacks_

[OnPlayerOpenPauseMenu](https://github.com/KingHual/SA-MP-Plus/wiki/OnPlayerOpenPauseMenu)

[OnPlayerEnterPauseSubmenu](https://github.com/KingHual/SA-MP-Plus/wiki/OnPlayerEnterPauseSubmenu)
# OnPlayerClosePauseMenu
_Gets called when a player closes the [main menu](https://github.com/KingHual/SA-MP-Plus/wiki/Images#main-menu)_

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

_Callbacks_

[OnPlayerOpenPauseMenu](https://github.com/KingHual/SA-MP-Plus/wiki/OnPlayerOpenPauseMenu)
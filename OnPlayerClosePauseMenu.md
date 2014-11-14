# OnPlayerClosePauseMenu
_Gets called when a player closes the <a href="https://github.com/KingHual/SA-MP-Plus/wiki/Images#main-menu" target="_blank">main menu</a>_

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
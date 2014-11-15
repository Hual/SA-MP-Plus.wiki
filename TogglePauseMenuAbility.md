# TogglePauseMenuAbility
_Allows or denies access to the <a href="https://github.com/KingHual/SA-MP-Plus/wiki/Images#pause-menu" target="_blank">pause menu</a>_

<img width="12" height="12" src="http://i.imgur.com/qoA6fyi.png" alt="Note" /> If a player tries to enter the main menu while he/she has no permission to, the mouse will stop working.

***

## Parameters

```pawn 
playerid
```
The player's id.

```pawn 
bool:toggle
```
Whether to allow access or not.

Can be ```true``` or ```false```.

## Returns
```pawn
    0 if the player is not connected
```

### Usage
```pawn

CMD:togglepause(playerid, params[])
{
	new targetid, bool:toggle;
	if(sscanf(params, "ub", targetid, toggle)) return SendClientMessage(playerid, -1, "Correct usage: /togglepause playerid 1/0");

	if(!IsPlayerConnected(targetid)) return SendClientMessage(playerid, -1, "The requested player is not connected");
	if(!IsUsingSAMPP(targetid)) return SendClientMessage(playerid, -1, "The requested player doesn't have the SA-MP+ plugin installed");

	TogglePauseMenuAbility(playerid, toggle);

	SendClientMessage(playerid, -1, "The requested player will now/not be able to view the main menu");

	return 1;
}

```
**See also**

[IsPlayerInPauseMenu](https://github.com/KingHual/SA-MP-Plus/wiki/IsPlayerInPauseMenu)

[TogglePlayerFrozen](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePlayerFrozen)

[TogglePlayerSwitchReload](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePlayerSwitchReload)

_Callbacks_

[OnPlayerOpenPauseMenu](https://github.com/KingHual/SA-MP-Plus/wiki/OnPlayerOpenPauseMenu)

[OnPlayerClosePauseMenu](https://github.com/KingHual/SA-MP-Plus/wiki/OnPlayerClosePauseMenu)

[OnPlayerEnterPauseSubmenu](https://github.com/KingHual/SA-MP-Plus/wiki/OnPlayerEnterPauseSubmenu)
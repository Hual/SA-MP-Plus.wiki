# TogglePlayerAction
_Allows or denies a player from performing a specific [action](https://github.com/KingHual/SA-MP-Plus/wiki/Player-Action-IDs)_


***

## Parameters

```pawn 
playerid
```
The player's id.

```pawn
actionid
```

The [action](https://github.com/KingHual/SA-MP-Plus/wiki/Player-Action-IDs) id.

```pawn 
bool:toggle
```
Whether to allow access or not.

Can be ```true``` or ```false```.

### Usage
```pawn

CMD:togglejump(playerid, params[])
{
	new targetid, bool:toggle;
	if(sscanf(params, "ub", targetid, toggle)) return SendClientMessage(playerid, -1, "Correct usage: /togglejump playerid 1/0");

	if(!IsPlayerConnected(targetid)) return SendClientMessage(playerid, -1, "The requested player is not connected");
	if(!IsUsingSAMPP(targetid)) return SendClientMessage(playerid, -1, "The requested player doesn't have the SA-MP+ plugin installed");

	TogglePlayerAction(playerid, PLAYER_ACTION_JUMP , toggle);

	if(!toggle)
	{
		SendClientMessage(playerid, -1, "The requested player will not be able to jump!");
		//Send a message to the requested player
		SendClientMessage(targetid, -1, "You can no longer jump!");
	}
	else
	{
		SendClientMessage(playerid, -1, "The requested player will now be able to jump!");
		//Send a message to the requested player
		SendClientMessage(targetid, -1, "You can now jump!");
	}

	return 1;

}
```
**See Also**

[ToggleHUDComponentForPlayer](https://github.com/KingHual/SA-MP-Plus/wiki/ToggleHUDComponentForPlayer)

[TogglePauseMenuAbility](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePauseMenuAbility)

[TogglePlayerDriveOnWater](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePlayerDriveOnWater)

[TogglePlayerFrozen](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePlayerFrozen)

[TogglePlayerSwitchReload](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePlayerSwitchReload)

[TogglePlayerInfiniteRun](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePlayerInfiniteRun)

[TogglePlayerVehicleBlips](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePlayerVehicleBlips)

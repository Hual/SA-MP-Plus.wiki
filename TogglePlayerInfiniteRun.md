# TogglePlayerInfiniteRun
_Allows or denies a player from running without getting fatigue_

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

CMD:togglerun(playerid, params[])
{
	//If the player has the SA-MP+ plugin installed
	if(IsUsingSAMPP(playerid))
	{
		static bool:infiniteEnergy[MAX_PLAYERS];

		//If the player is already immune to tiredness
		if(infiniteEnergy[playerid])
		{
			TogglePlayerInfiniteRun(playerid, false);

			SendClientMessage(playerid, -1, "You are no longer immune from tiredness");

			infiniteEnergy[playerid] = false;
		}
		//If not
		else
		{
			TogglePlayerInfiniteRun(playerid, true);

			SendClientMessage(playerid, -1, "You are now immune from tiredness");

			infiniteEnergy[playerid] = true;
		}

	}
	//If not
	else
	{
		SendClientMessage(playerid, -1, "You need the SA-MP+ plugin");
	}
	return 1;
}
```
**See Also**

[TogglePlayerSwitchReload](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePlayerSwitchReload)

[TogglePlayerVehicleBlips](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePlayerVehicleBlips)

[TogglePlayerInfiniteRun](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePlayerInfiniteRun)


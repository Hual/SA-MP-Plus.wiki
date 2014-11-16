# TogglePlayerSwitchReload
_Allows or denies a player's gun to automatically reload after switching guns_


***

## Parameters

```pawn 
playerid
```
The player's id.

```pawn 
bool:toggle
```
Whether to auto reload or not.

Can be ```true``` or ```false```.

## Returns
```pawn
    0 if the player is not connected
```

### Usage
```pawn

CMD:toggleswitch(playerid, params[])
{
	//If the player has the SA-MP+ plugin installed
	if(IsUsingSAMPP(playerid))
	{

		static bool:switchEnabled[MAX_PLAYERS];

		//If the player's gun will already reload after switching guns
		if(switchEnabled[playerid])
		{
			TogglePlayerSwitchReload(playerid, false);

			SendClientMessage(playerid, -1, "Your gun will no longer reload once you switch guns");

			switchEnabled[playerid] = false;
		}
		//If not
		else
		{
			TogglePlayerSwitchReload(playerid, true);

			SendClientMessage(playerid, -1, "Your gun will now reload after switching guns");

			switchEnabled[playerid] = true;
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

[TogglePlayerDriveOnWater](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePlayerDriveOnWater)

[TogglePlayerVehicleBlips](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePlayerVehicleBlips)

[TogglePlayerInfiniteRun](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePlayerInfiniteRun)


# TogglePlayerDriveOnWater
_Allows or denies a player from <a href="https://github.com/KingHual/SA-MP-Plus/wiki/Images#driving-on-water" target="_blank">driving on water</a>_

<img width="12" height="12" src="http://i.imgur.com/qoA6fyi.png" alt="Note" /> This function only works for cars.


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

## Returns
```pawn
    0 if the player is not connected
```

### Usage
```pawn

CMD:driveonwater(playerid, params[])
{
	//If the player has SA-MP+ installed
	if(IsUsingSAMPP(playerid))
	{
		static bool:driveOnWater[MAX_PLAYERS];

		//If the player can already drive on water
		if(driveOnWater[playerid])
		{
			SendClientMessage(playerid, -1, "You can no longer drive on water");

			TogglePlayerDriveOnWater(playerid, 0);

			driveOnWater[playerid] = false;
		}
		//If he can't
		else
		{
			SendClientMessage(playerid, -1, "You can now drive on water");

			TogglePlayerDriveOnWater(playerid, 1);

			driveOnWater[playerid] = true;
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


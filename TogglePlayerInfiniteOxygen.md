# TogglePlayerInfiniteOxygen
_Allows or denies a player from having infinite oxygen levels_


***

## Parameters

```pawn 
playerid
```
The player's id.

```pawn 
bool:toggle
```
Whether to allow the player to have infinite oxygen or not.

Can be ```true``` or ```false```.

## Returns
```pawn
    0 if the player is not connected
```

### Usage
```pawn

CMD:toggleoxygen(playerid, params[])
{
	//If the player has the SA-MP+ plugin installed
	if(IsUsingSAMPP(playerid))
	{
		static bool:infiniteOxygen[MAX_PLAYERS];

		//If the player is already has infinite oxygen levels
		if(infiniteOxygen[playerid])
		{
			TogglePlayerInfiniteOxygen(playerid, false);

			SendClientMessage(playerid, -1, "You no longer have infinite oxygen");

			infiniteOxygen[playerid] = false;
		}
		//If not
		else
		{
			TogglePlayerInfiniteOxygen(playerid, true);

			SendClientMessage(playerid, -1, "You now have infinite oxygen");

			infiniteOxygen[playerid] = true;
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

[ToggleWaterBuoyancy](https://github.com/KingHual/SA-MP-Plus/wiki/ToggleWaterBuoyancy)

[TogglePlayerInfiniteRun](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePlayerInfiniteRun)


# ToggleWaterBuoyancy
_Allows or denies water physics from affecting the player_

<img width="12" height="12" src="http://i.imgur.com/qoA6fyi.png" alt="Note" /> This function will not work for vehicles.

***

## Parameters

```pawn 
playerid
```
The player's id.

```pawn 
bool:toggle
```
Whether to allow the water physics to take effect or not.

Can be ```true``` or ```false```.

## Returns
```pawn
    0 if the player is not connected
```

### Usage
```pawn

CMD:togglebuoyancy(playerid, params[])
{
	//If the player has the SA-MP+ plugin installed
	if(IsUsingSAMPP(playerid))
	{
		static bool:waterPhysics[MAX_PLAYERS];

		//If the player gets affected by water physics
		if(waterPhysics[playerid])
		{
			ToggleWaterBuoyancy(playerid, false);

			SendClientMessage(playerid, -1, "You can no longer go through water!");

			waterPhysics[playerid] = false;
		}
		//If not
		else
		{
			ToggleWaterBuoyancy(playerid, true);

			SendClientMessage(playerid, -1, "You can now go through water!");

			waterPhysics[playerid] = true;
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

[TogglePlayerInfiniteOxygen](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePlayerInfiniteOxygen)

[TogglePlayerInfiniteRun](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePlayerInfiniteRun)


# ToggleNightvision
_Enables or disables <a href="https://github.com/KingHual/SA-MP-Plus/wiki/Images#night-vision" target="_blank">night vision</a> for a player_


***

## Parameters

```pawn 
playerid
```
The player's id.

```pawn 
bool:toggle
```
Whether to enable it or not.

Can be ```true``` or ```false```.

## Returns
```pawn
    0 if the player is not connected
```

### Usage
```pawn

CMD:togglenight(playerid, params[])
{
	//If the player has the SA-MP+ plugin installed
	if(IsUsingSAMPP(playerid))
	{
		new bool:toggle;
		if(sscanf(params, "b", toggle)) return SendClientMessage(playerid, -1, "Correct usage: /togglenight 1/0");

		ToggleNightVision(playerid, toggle);

		if(toggle)
			SendClientMessage(playerid, -1, "Night vision is now enabled");
		else
			SendClientMessage(playerid, -1, "Night vision has been disabled");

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

[ToggleWaterEffect](https://github.com/KingHual/SA-MP-Plus/wiki/ToggleWaterEffect)

[ToggleThermalVision](https://github.com/KingHual/SA-MP-Plus/wiki/ToggleThermalVision)

[TogglePlayerDriveOnWater](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePlayerDriveOnWater)


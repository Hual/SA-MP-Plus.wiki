# ToggleUnderwaterEffect
_Enables or disables the "<a href="https://github.com/KingHual/SA-MP-Plus/wiki/Images#the-underwater-effect" target="_blank">Underwater effect</a>" for a player_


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

CMD:togglewatereffect(playerid, params[])
{
	//If the player has the SA-MP+ plugin installed
	if(IsUsingSAMPP(playerid))
	{
		new bool:toggle;
		if(sscanf(params, "b", toggle)) return SendClientMessage(playerid, -1, "Correct usage: /togglewatereffect 1/0");

		ToggleUnderwaterEffect(playerid, toggle);

		if(toggle)
			SendClientMessage(playerid, -1, "Underwater effect is now enabled");
		else
			SendClientMessage(playerid, -1, "Underwater effect has been disabled");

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

[ToggleNightVision](https://github.com/KingHual/SA-MP-Plus/wiki/ToggleNightVision)

[ToggleThermalVision](https://github.com/KingHual/SA-MP-Plus/wiki/ToggleThermalVision)

[TogglePlayerDriveOnWater](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePlayerDriveOnWater)


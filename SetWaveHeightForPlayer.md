# SetWaveHeightForPlayer
_Sets a **player's** <a href="https://github.com/KingHual/SA-MP-Plus/wiki/Images#modified-wave-height" target="_blank">wave height</a>_

<img src="http://i.imgur.com/6q9ud44.png" alt="tip"/> Default value is around 0.00 - 1.00

***

## Parameters

```pawn 
playerid
```
The player's id.

```pawn
float:height
```
The height of the waves.


## Returns
```pawn
    0 if the player is not connected
```

### Usage
```pawn

CMD:setwaveheight(playerid, params[])
{
	//If the player has the SA-MP+ plugin installed
	if(IsUsingSAMPP(playerid))
	{
		new Float:waveHeight;
		
		if(sscanf(params, "f", waveHeight)) return SendClientMessage(playerid, -1, "Correct usage: /setwaveheight height");

		SetWaveHeightForPlayer(playerid, waveHeight);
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

[SetWaveHeightForAll](https://github.com/KingHual/SA-MP-Plus/wiki/SetWaveHeightForAll)

[ToggleWaterBuoyancy](https://github.com/KingHual/SA-MP-Plus/wiki/ToggleWaterBuoyancy)

[TogglePlayerInfiniteOxygen](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePlayerInfiniteOxygen)
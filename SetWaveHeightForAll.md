# SetWaveHeightForAll
_Sets **everyone's** [<a href="https://github.com/KingHual/SA-MP-Plus/wiki/Images#modified-wave-height" target="_blank">wave height</a>_

<img src="http://i.imgur.com/6q9ud44.png" alt="tip"/> Default value is around 0.00 - 1.00

***

## Parameters

```pawn
float:height
```
The height of the waves.


## Returns
```pawn
    1 on all occasions
```

### Usage
```pawn

CMD:setwaveheightforall(playerid, params[])
{
	new Float:waveHeight;
		
	if(sscanf(params, "f", waveHeight)) return SendClientMessage(playerid, -1, "Correct usage: /setwaveheightforall height");

	SetWaveHeightForAll(waveHeight);

	return 1;
}
```

**See Also**

[SetWaveHeightForPlayer](https://github.com/KingHual/SA-MP-Plus/wiki/SetWaveHeightForPlayer)

[ToggleWaterBuoyancy](https://github.com/KingHual/SA-MP-Plus/wiki/ToggleWaterBuoyancy)

[TogglePlayerInfiniteOxygen](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePlayerInfiniteOxygen)
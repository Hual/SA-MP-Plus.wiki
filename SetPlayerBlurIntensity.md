# SetPlayerBlurIntensity
_Sets a player's <a href="https://github.com/KingHual/SA-MP-Plus/wiki/Images#modified-blur-intensity" target="_blank">blur effect</a> intensity_

<img src="http://i.imgur.com/6q9ud44.png" alt="tip"/>To turn off the blur effect, set the intensity to 0

***

## Parameters

```pawn 
playerid
```
The player's id.

```pawn
intensity
```
The intensity of the effect.


## Returns
```pawn
    0 if the player is not connected
```

### Usage
```pawn

CMD:setblurintensity(playerid, params[])
{
	//If the player has the SA-MP+ plugin installed
	if(IsUsingSAMPP(playerid))
	{
		new intensity;
		
		if(sscanf(params, "i", intensity)) return SendClientMessage(playerid, -1, "Correct usage: /setblurintensity intensity");

		SetPlayerBlurIntensity(playerid, intensity);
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

[SetPlayerGameSpeed](https://github.com/KingHual/SA-MP-Plus/wiki/SetPlayerGameSpeed)

[SetPlayerHUDComponentColour](https://github.com/KingHual/SA-MP-Plus/wiki/SetPlayerHUDComponentColour)

[TogglePlayerAction](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePlayerAction)
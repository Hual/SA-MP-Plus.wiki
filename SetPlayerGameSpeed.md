# SetPlayerGameSpeed
_Sets a player's game speed_

<img src="http://i.imgur.com/6q9ud44.png" alt="tip"/>Default value is 1.00

***

## Parameters

```pawn 
playerid
```
The player's id.

```pawn
float:speed
```
The speed of the game.


## Returns
```pawn
    0 if the player is not connected
```

### Usage
```pawn

CMD:setgamespeed(playerid, params[])
{
	//If the player has the SA-MP+ plugin installed
	if(IsUsingSAMPP(playerid))
	{
		new Float:speed;
		
		if(sscanf(params, "f", speed)) return SendClientMessage(playerid, -1, "Correct usage: /setgamespeed speed");

		SetPlayerGameSpeed(playerid, speed);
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

[SetPlayerBlurIntensity](https://github.com/KingHual/SA-MP-Plus/wiki/SetPlayerBlurIntensity)

[SetPlayerPedAnims](https://github.com/KingHual/SA-MP-Plus/wiki/SetPlayerPedAnims)

[SetRadioStationForPlayer](https://github.com/KingHual/SA-MP-Plus/wiki/SetRadioStationForPlayer)
# SetPlayerPedAnims
_Sets a player's animation set to the skin's default ones_

***

## Parameters

```pawn 
playerid
```
The player's id.

```pawn
bool:Toggle
```
Whether you want the player to use the skin's default animation set or not.

Can be either ```true``` or ```false```.


## Returns
```pawn
    0 if the player is not connected
```

### Usage
```pawn

CMD:defaultanims(playerid, params[])
{
	//If the player has SA-MP+ installed
	if(IsUsingSAMPP(playerid))
	{
		static bool:defaultAnim[MAX_PLAYERS];

		//If the player is already using the default animation set
		if(defaultAnim[playerid])
		{
			SendClientMessage(playerid, -1, "You are now using CJ's animation set");

			SetPlayerPedAnims(playerid, false);

			defaultAnim[playerid] = false;
		}
		//If not
		else
		{
			SendClientMessage(playerid, -1, "You are now using your skin's animation set");

			SetPlayerPedAnims(playerid, true);

			defaultAnim[playerid] = true;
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

[SetPlayerGameSpeed](https://github.com/KingHual/SA-MP-Plus/wiki/SetPlayerGameSpeed)

[SetWaveHeightForPlayer](https://github.com/KingHual/SA-MP-Plus/wiki/SetWaveHeightForPlayer)

[SetBlurIntensity](https://github.com/KingHual/SA-MP-Plus/wiki/SetBlurIntensity)
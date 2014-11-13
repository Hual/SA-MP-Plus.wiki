# SetPlayerAircraftHeight
_Sets the max achievable height gain able with an aircraft._

<img src="http://i.imgur.com/6q9ud44.png" alt="tip"/> Default value is 800.00

***

## Parameters

```pawn 
playerid
```
The player's id.

```pawn 
float:height
```
The new height limit.

## Returns
```pawn
    0 if player is not connected
```

### Usage
```pawn

CMD:setmaxheight(playerid, params[])
{
	//If the player has the SA-MP+ plugin installed
	if(IsUsingSAMPP(playerid))
	{
	    new Float:height;
	    //If the entered parameters are incorrect, show him a message displaying the correct ones
	    if(sscanf(params, "f", height)) return SendClientMessage(playerid, -1, "Correct usage: /setmaxheight height");

	    //Set the max gainable height with a jetpack
	    SetPlayerAircraftHeight(playerid, height);

	    SendClientMessage(playerid, -1, "New max height set!");
	}
	else
	{
		SendClientMessage(playerid, -1, "You need the SA-MP+ plugin");
	}

    return 1;
}
```
**See also**

[GetPlayerAircraftHeight](https://github.com/KingHual/SA-MP-Plus/wiki/GetPlayerAircraftHeight)

[GetPlayerJetpackHeight](https://github.com/KingHual/SA-MP-Plus/wiki/GetPlayerJetpackHeight)

[SetPlayerJetpackHeight](https://github.com/KingHual/SA-MP-Plus/wiki/SetPlayerAircraftHeight)

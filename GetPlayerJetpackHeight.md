# GetPlayerJetpackHeight
_Returns the max achievable height gain able with a jet pack._

***

## Parameters

```pawn 
playerid
```
The player's id.


## Returns
```pawn
    float:height
```

### Usage
```pawn
CMD:getmaxheight(playerid, params[])
{
	//If the player has the SA-MP+ plugin installed
	if(IsUsingSAMPP(playerid))
	{
	    new string[128];

	    format(string, sizeof(string), "The max gain able height with a jet pack is: %f", GetPlayerJetpackHeight(playerid));

	    SendClientMessage(playerid, -1, string);

	}
	else
	{
		SendClientMessage(playerid, -1, "You need the SA-MP+ plugin");
	}

    return 1;
}
```
**See also**

[SetPlayerJetpackHeight](https://github.com/KingHual/SA-MP-Plus/wiki/SetPlayerJetpackHeight)

[GetPlayerAircraftHeight](https://github.com/KingHual/SA-MP-Plus/wiki/GetPlayerAircraftHeight)

[SetPlayerAircraftHeight](https://github.com/KingHual/SA-MP-Plus/wiki/SetPlayerAircraftHeight)

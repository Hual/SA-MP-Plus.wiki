# GetPlayerAircraftHeight
_Returns the max achievable height gain able with an aircraft._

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

	    format(string, sizeof(string), "The max gain able height with an aircraft is: %f", GetPlayerAircraftHeight(playerid));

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

[SetPlayerAircraftHeight](https://github.com/KingHual/SA-MP-Plus/wiki/SetPlayerAircraftHeight)

[GetPlayerJetpackHeight](https://github.com/KingHual/SA-MP-Plus/wiki/GetPlayerJetpackHeight)

[SetPlayerJetpackHeight](https://github.com/KingHual/SA-MP-Plus/wiki/SetPlayerJetpackHeight)
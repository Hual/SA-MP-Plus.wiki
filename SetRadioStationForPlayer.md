# SetRadioStationForPlayer
_Sets a player's radio station_

***

## Parameters

```pawn 
playerid
```
The player's id.
```pawn
stationid
```
The [station id](https://github.com/KingHual/SA-MP-Plus/wiki/Radio-Stations).


## Returns
```pawn
    0 if player is not connected
```

### Usage
```pawn

CMD:setradio(playerid, params[])
{
	//If the player has the SA-MP+ plugin installed
	if(IsUsingSAMPP(playerdid))
	{
		new stationId, targetid;
		//If the player entered the wrong parameters, send him a message with the correct ones
		if(sscanf(params, "ui", targetid, stationId)) return SendClientMessage(playerid, -1, "Correct usage: /setradio playerid stationid");

		if(!IsPlayerConnected(targetid)) return SendClientMessage(playerid, -1, "The requested player doesn't appear to be online");
		if(!IsPlayerInAnyVehicle(targetid)) return SendClientMessage(playerid, -1, "The requested player is not in a vehicle");

		//If the stationId variable is less than 1 or greater than 13, tell the user the correct range
		if(stationId < 1 || stationId > 13) return SendClientMessage(playerid, -1, "Radio IDs range from 1-13");

		//Set the player's radio station
		SetRadioStationForPlayer(targetid, stationId);

		//Send message telling the user that the radio station has been changed
		SendClientMessage(playerid, -1, "The requested player's radio station has been changed successfully");
	}
	else
	{
		SendClientMessage(playerid, -1, "You need the SA-MP+ plugin");
	}

	return 1;
}
```

**See also**

[GetPlayerRadioStation](https://github.com/KingHual/SA-MP-Plus/wiki/GetPlayerRadioStation)

_Callbacks_

[OnPlayerChangeRadioStation](https://github.com/KingHual/SA-MP-Plus/wiki/OnPlayerChangeRadioStation)
# GetPlayerRadioStation
_Retrieves the player's current [radio station ID](https://github.com/KingHual/SA-MP-Plus/wiki/Radio-Stations)_


***

## Parameters

```pawn 
playerid
```
The player's id.

## Returns
```pawn
    0 if the player is not in a vehicle
```
Else
```pawn
   Returns the station ID
```

### Usage
```pawn

CMD:getradio(playerid, params[])
{
	//If the player has the SA-MP+ plugin installed
	if(IsUsingSAMPP(playerid))
	{
	    new targetid;
	    //If the entered parameters are incorrect, show him a message displaying the correct ones
	    if(sscanf(params, "u", targetid)) return SendClientMessage(playerid, -1, "Correct usage: /getradio targetid");

	    if(IsPlayerInAnyVehicle(targetid))
	    {
	        new radioId = GetPlayerRadioStation(targetid);
	        //You now have the player's radio id stored in the variable radioId
	    }
	    else
	    {
	        SendClientMessage(playerid, -1, "The requested player is not in a vehicle");
	    }
	}
	else
	{
		SendClientMessage(playerid, -1, "You need the SA-MP+ plugin");
	}

    return 1;  
}
```
**See also**

[SetRadioStationForPlayer](https://github.com/KingHual/SA-MP-Plus/wiki/SetRadioStationForPlayer)

_Callbacks_

[OnPlayerChangeRadioStation](https://github.com/KingHual/SA-MP-Plus/wiki/OnPlayerChangeRadioStation)
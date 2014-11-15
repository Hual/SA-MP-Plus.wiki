# OnPlayerChangeRadioStation
_Gets called when a player's [radio station](https://github.com/KingHual/SA-MP-Plus/wiki/Radio-Stations) changes_


***

## Parameters

```pawn 
playerid
```
The player's id.

```pawn
stationid
```

The new radio's [station id](https://github.com/KingHual/SA-MP-Plus/wiki/Radio-Stations).

```pawn
vehicleid
```

The ID of the vehicle that the player was in.

### Usage
```pawn

public OnPlayerChangeRadioStation(playerid, stationid, vehicleid)
{
    new string[128];

    switch(stationid)
    {
    	//If the player tuned into Playback FM
        case RADIO_PLAYBACKFM:
        {
            format(string, sizeof(string), "You're now listening to Playback FM(%d)", stationid);
        }
        //If the player tuned into K Rose
        case RADIO_KROSE:
        {
            format(string, sizeof(string), "You're now listening to K Rose FM(%d)", stationid);
        }
        //If the player tuned into K-DST
        case RADIO_KDST:
        {
            format(string, sizeof(string), "You're now listening to K-DST FM(%d)", stationid);
        }
        //Else
        default:
        {
            format(string, sizeof(string), "You're now listening to radio station id %d", stationid);
        }
    }

    SendClientMessage(playerid, -1, string);
}
```

**See Also**

[GetPlayerRadioStation](https://github.com/KingHual/SA-MP-Plus/wiki/GetPlayerRadioStation)

[SetRadioStationForPlayer](https://github.com/KingHual/SA-MP-Plus/wiki/SetRadioStationForPlayer)

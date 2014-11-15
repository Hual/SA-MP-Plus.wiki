# TogglePlayerDriveOnWater
_Allows or denies a player from <a href="https://github.com/KingHual/SA-MP-Plus/wiki/Images#driving-on-water" target="_blank">driving on water</a>_

<img width="12" height="12" src="http://i.imgur.com/qoA6fyi.png" alt="Note" /> This function only works for cars.


***

## Parameters

```pawn 
playerid
```
The player's id.

```pawn 
bool:toggle
```
Whether to allow access or not.

Can be ```true``` or ```false```.

## Returns
```pawn
    0 if the player is not connected
```

### Usage
```pawn

bool:driveOnWater[MAX_PLAYERS];
```
**See Also**

[TogglePlayerSwitchReload](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePlayerSwitchReload)

[TogglePlayerVehicleBlips](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePlayerVehicleBlips)

[TogglePlayerInfiniteRun](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePlayerInfiniteRun)


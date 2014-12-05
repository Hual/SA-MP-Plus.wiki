# ToggleHUDComponentForPlayer
_Shows or hides a HUD(heads-up display) [component](https://github.com/KingHual/SA-MP-Plus/wiki/HUD-Components) for a player._

***

## Parameters

```pawn 
playerid
```
The player's id.

```pawn 
componentid
```
The [HUD Component ID](https://github.com/KingHual/SA-MP-Plus/wiki/HUD-Components).

```pawn 
bool:toggle
```
Whether to show it or not.

Can be ```true``` or ```false```.

## Returns
```pawn
    0 if the player is not connected
```

### Usage
```pawn

public OnPlayerSpawn(playerid)
{
	//Hide the minimap for the player
	ToggleHUDComponentForPlayer(playerid, HUD_COMPONENT_MINIMAP, false);
}

```
**See also**

[IsPlayerInPauseMenu](https://github.com/KingHual/SA-MP-Plus/wiki/IsPlayerInPauseMenu)

[TogglePlayerFrozen](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePlayerFrozen)

[TogglePlayerSwitchReload](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePlayerSwitchReload)
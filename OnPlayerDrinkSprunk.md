# OnPlayerDrinkSprunk
_Gets called when a player drinks from a <a href="https://github.com/KingHual/SA-MP-Plus/wiki/Images#vending-machine" target="_blank">vending machine</a>_

<img width="12" height="12" src="http://i.imgur.com/qoA6fyi.png" alt="Note" /> This callback gets called before the player's health is increased.

***

## Parameters

```pawn 
playerid
```
The player's id.


### Usage
```pawn

public OnPlayerDrinkSprunk(playerid)
{
	SendClientMessage(playerid, -1, "You've drank from a vending machine!");
}
```

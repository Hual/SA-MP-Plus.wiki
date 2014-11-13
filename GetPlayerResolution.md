# GetPlayerResolution
_Retrieves the player's game resolution_


***

## Parameters

```pawn 
playerid
```
The player's id.

## Returns
```pawn
    1 on all occasions
```

### Usage
```pawn

CMD:getresolution(playerid, params[])
{
	new string[128];

	new X, Y;

	GetPlayerResolution(playerid, X, Y);

	format(string, sizeof(string), "Your resolution is: %d x %d", X, Y);

	SendClientMessage(playerid, -1, string);

	return 1;
}
```
**See also**

_Callbacks_

[OnPlayerResolutionChange](https://github.com/KingHual/SA-MP-Plus/wiki/OnPlayerResolutionChange)
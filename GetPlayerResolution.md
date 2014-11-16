# GetPlayerResolution
_Retrieves the player's game resolution_


***

## Parameters

```pawn 
playerid
```
The player's id.

```pawn
X
```

A variable that'll hold the amount of horizontal pixels(width).

```pawn
Y
```

A variable that'll hold the amount of vertical pixels(height).

## Returns
```pawn
    1 on all occasions
```

### Usage
```pawn

CMD:getresolution(playerid, params[])
{
	//If the player has the SA-MP+ plugin installed
	if(IsUsingSAMPP(playerid))
	{
		new string[128];

		new X, Y;

		GetPlayerResolution(playerid, X, Y);

		format(string, sizeof(string), "Your resolution is: %d x %d", X, Y);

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

_Callbacks_

[OnPlayerResolutionChange](https://github.com/KingHual/SA-MP-Plus/wiki/OnPlayerResolutionChange)
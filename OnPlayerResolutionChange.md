# OnPlayerResolutionChange
_Gets called when a player's resolution changes_

<img width="12" height="12" src="http://i.imgur.com/qoA6fyi.png" alt="Note" /> This callback gets called once when a player joins.

<img width="12" height="12" src="http://i.imgur.com/qoA6fyi.png" alt="Note" /> If you use [GetPlayerResolution](https://github.com/KingHual/SA-MP-Plus/wiki/GetPlayerResolution) under this callback, it'll return the player's _old_ resolution(it won't match the X and Y parameters in this callback).

***

## Parameters

```pawn 
playerid
```
The player's id.

```pawn
X
```

The amount of horizontal pixels - width.

```pawn
Y
```

The amount of vertical pixels - height.

### Usage
```pawn

public OnPlayerResolutionChange(playerid, X, Y)
{
	new string[128];

	format(string, sizeof(string), "Your new resolution is %d x %d", X, Y);

	SendClientMessage(playerid, -1, string);
}
```

**See Also**

[GetPlayerResolution](https://github.com/KingHual/SA-MP-Plus/wiki/GetPlayerResolution)


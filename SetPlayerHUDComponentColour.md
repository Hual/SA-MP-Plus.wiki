# SetPlayerHUDComponentColour
_Sets a player's <a href="https://github.com/KingHual/SA-MP-Plus/wiki/Images#modified-money-colour" target="_blank">HUD component colour</a>_

<img src="http://i.imgur.com/6q9ud44.png" alt="tip"/> Default value is 800.00

***

## Parameters

```pawn 
playerid
```
The player's id.

```pawn 
componentid
```
The <a href="https://github.com/KingHual/SA-MP-Plus/wiki/HUD-Components" target="_blank">component id</a>.

```pawn
colour
```
The new colour.

You can find a list of the default colours <a href="https://github.com/KingHual/SA-MP-Plus/wiki/HUD-Colours" target="_blank">here</a>.

## Returns
```pawn
    0 if player is not connected
```

### Usage
```pawn

#define COLOR_LIGHTGREEN 	0xA2E864FF

CMD:altermoneycolour(playerid, params[])
{
	//If the player has the SA-MP+ plugin installed
	if(IsUsingSAMPP(playerid))
	{
		//Set the money's color to light green
		SetPlayerHUDComponentColour(playerid, HUD_COMPONENT_MONEY, COLOR_LIGHTGREEN);
	}
	//If not
	else
	{
		SendClientMessage(playerid, -1, "You need the SA-MP+ plugin");
	}
}
```
**See also**

[ToggleHUDComponentForPlayer](https://github.com/KingHual/SA-MP-Plus/wiki/ToggleHUDComponentForPlayer)

[TogglePlayerDriveOnWater](https://github.com/KingHual/SA-MP-Plus/wiki/TogglePlayerDriveOnWater)

[SetPlayerJetpackHeight](https://github.com/KingHual/SA-MP-Plus/wiki/SetPlayerAircraftHeight)

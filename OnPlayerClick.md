# OnPlayerClick
_Gets called when a player clicks any of the 3 [mouse buttons](https://github.com/KingHual/SA-MP-Plus/wiki/Mouse-Buttons)_

***

## Parameters

```pawn 
playerid
```
The player's id.

```pawn 
type
```
Which [mouse button](https://github.com/KingHual/SA-MP-Plus/wiki/Mouse-Buttons) was pressed.

```pawn
X
```

The X-coordinate of the cursor at the time of the click

```pawn
Y
```

The Y-coordinate of the cursor at the time of the click

### Usage
```pawn

public OnPlayerClick(playerid, type, X, Y)
{
	new vehId = GetPlayerVehicleID(playerid);

	if(IsPlayerInAnyVehicle(playerid))
	{
		switch(type)
		{
			//If the player clicked the left mouse button
			case MOUSE_LEFT_CLICK:
			{
				//Add nitrous
				AddVehicleComponent(vehId, 1010);
				SendClientMessage(playerid, -1, "NOS Added!");
			}
			//if the player clicked the right mouse button
			case MOUSE_RIGHT_CLICK:
			{
				//Fix the vehicle
				RepairVehicle(vehId);
				SendClientMessage(playerid, -1, "Vehicle Repaired!");
			}
			//if the player clicked the middle mouse button
			case MOUSE_MIDDLE_CLICK:
			{
				//Flip the vehicle
				new Float:angle;
	            GetVehicleZAngle(vehId, angle);
	            SetVehicleZAngle(vehId, angle);
				SendClientMessage(playerid, -1, "Vehicle flipped!");
			}
		}
	}
}
```

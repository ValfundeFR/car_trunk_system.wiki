...
***
## Variables:
`Entity( 5 ).carInv` : table containing the content of the trunk from the car (entity) 5
***
## Functions:
🔵 `V.CTS.playSound( car, arg )`

**Description:**

_Play the opening / closing sound from a car trunk_

**Arguments:**

*  ``Entity`` car :  The car which will play the sound
*  ``Boolean`` arg : 
   - ``true`` : Opening sound
   - ``false`` : Closing sound

**Examples:**
```lua
V.CTS.playSound( Entity( 5 ), false ) -- Play the closing trunk sound on the entity 5

V.CTS.playSound( Entity( 5 ), true ) -- Play the opening trunk sound on the entity 5
```
---
🔵 `V.CTS.addToTrunk( car, item )`

**Description:**

_Insert an item to a car trunk_

**Arguments:**

*  ``Entity`` car :  The car in which you want to add the item
*  ``Entity`` item : The item you want to add in the trunk

**Examples:**
```lua
V.CTS.addToTrunk( Entity( 5 ), Entity( 6 ) ) -- Insert the entity 6 into the trunk of the car (entity) 5

```
---
🔵 `V.CTS.openTrunkBodygroup( car )`

**Description:**

_Open the trunk thanks to the bodygroup of the car ( only working if there is a registered bodygroup from the car )_

**Arguments:**

*  ``Entity`` car :  The car you want to open the trunk

**Examples:**
```lua
V.CTS.openTrunkBodygroup( Entity( 5 ) ) -- Open the trunk from the car (entity) 5
```
---
🔵 `V.CTS.closeTrunkBodygroup( car )`

**Description:**

_Close the trunk thanks to the bodygroup of the car ( only working if there is a registered bodygroup from the car )_

**Arguments:**

*  ``Entity`` car :  The car you want to close the trunk

**Examples:**
```lua
V.CTS.closeTrunkBodygroup( Entity( 5 ) ) -- Close the trunk from the car (entity) 5
```
---
🔵 `V.CTS.removeEntity( car, ID )`

**Description:**

_Remove an entity from the trunk_

**Arguments:**

*  ``Entity`` car :  The car you want to close the trunk
*  ``Integer`` ID : The index from the table of the entity you want to remove

**Examples:**

1. 
```lua
-- Drop all items from the trunk
-- car is a vehicle in the server...
if car.carInv then -- check if the car has a trunk
    for i = 1, #car.carInv do
        V.CTS.removeEntity( car, 1 )
    end
end
```

2. 
```lua
V.CTS.removeEntity( Entity( 5 ), 4 ) -- Remove the fourth item from the trunk of the car (entity) 5
```
---
🔵 `V.CTS.openTrunk( player, car )`

**Description:**

_Open to a player the trunk of a car_

**Arguments:**

*  ``Entity`` player : The player to whom you want to open the trunk
*  ``Entity`` car :  The car from which you want to open the trunk

**Examples:**

1. 
```lua
-- Open the trunk from the car (entity) 5 to all players
for _, v in pairs( player.GetAll( ) ) do
    V.CTS.openTrunk( v, Entity( 5 ) )
end
```

2. 
```lua
V.CTS.openTrunk( Entity( 1 ), Entity( 5 ) ) -- Open the trunk to the player (entity) 1 from the car (entity) 5
```
---
🔵 `V.CTS.cleanTrunk( car )`

**Description:**

_Clean the trunk from a car_

**Arguments:**

*  ``Entity`` car :  The car from which you want to clean the trunk

**Examples:**

1. 
```lua
-- Clean the trunk for every cars on the server
for _, car in pairs( ents.FindByClass( "prop_vehicle_jeep" ) do
    V.CTS.cleanTrunk( car )
end
```

2. 
```lua
V.CTS.cleanTrunk( Entity( 5 ) ) -- Clean the trunk from the car (entity) 5
```
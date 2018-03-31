
<a href="http://tinypic.com?ref=22gx0g" target="_blank"><img src="http://i64.tinypic.com/22gx0g.png" border="0"></a>

## GameController
Holds an instance of World and manipulates the world when prompted by the View. Saves, loads, and updates the rest of the Model.
* Level: an instance of World which is to be controlled
* Character: an instance of Character for the game
* Points: Keeps the number of points the player has earned throughout the game

## World


## WorldObject   
Abstract base class for all objects in the World.   
* Image: String of the filename for the image that will represent that object in the View
* Spot: Current Location on the grid of the game

## Animate
Abstract base class for all moving objects in the World which inherits from the WorldObject class.


## Terrain


## Stick
The weapon object to be wielded by the character
* Damage: The integer amount of Hit points the stick removes in a single attack

## Character


## Animals
Abstract base class for all enemies which inherits from the Animate class.
* 

## Bear
A member of the Animals class
* 

## Wolf
A member of the Animals class
* 


## Squirrel
A member of the Animals class
* 


## Stump
A member of the terrain class. Holds objects such as a new stick to be obtained when the Stump is destroyed
* Object: The WorldObject, usually a Stick, to be released when the Stump runs out of Hit points
* HitPoints: The amount of damage the stump must take to be destroyed and release its Object
## Wall
A member of the terrain class.

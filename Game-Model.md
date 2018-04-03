
<a href="http://tinypic.com?ref=34e9m2s" target="_blank"><img src="http://i66.tinypic.com/34e9m2s.png" border="0"></a>

## GameController
Holds an instance of World and manipulates the world when prompted by the View. Saves, loads, and updates the rest of the Model.    
Variables:   
* Username: string used to identify the saved file
* Level: an instance of World which is to be controlled
* Player: an instance of Character for the game
* Points: Keeps the number of points the player has earned throughout the game
* Stars: Keeps track of the number of stars the player has collected, out of three

Methods:
* Load(): Loads the string from the save file, and processes it to construct a proper levels
* Save(): Saves the current state of the game to a file
* Update(): Updates the Model based on user input or time progressing
* IsGameOver(): Holds a bool value that determines if the criteria is met for the game to be over

## World
Contains a two dimensional array of Squares and a list of WorldObjects to be manipulated by the GameController    
Variables:
* WorldObj: List of WorldObjects
* Size: the number of columns and rows in the World
* Difficulty: Integer representing how hard the level is; to be multiplied by certain factors of the enemies and their point values (0 for Cheat Mode, 1 for Easy, 2 for Medium, and 3 for Hard)
* Squares: 2D array of the enumerated type 'SquareState' which tells the type of each square in the World Grid

Methods:
* Configure():Instantiates the World and all WorldObjects based on the difficulty chosen

## WorldObject   
Abstract base class for all objects in the World.     
Variables:   
* Image: String of the filename for the image that will represent that object in the View
* Spot: Current Location on the grid of the game

Methods:

* Save(): converts the object's properties to a comma-delimited string, and returns it
* Load(): Takes a string and parses it into the object's various properties that are not constants

## Animate
Abstract base class for all moving objects in the World which inherits from the WorldObject class.     

Variables:    
* Damage: The integer amount of Hit points the Animal or Character removes in a single attack
* Dead: Determines whether the Hit Points are at or below zero
* HitPoints: The amount of damage the character or animal must take to die
* Speed: The distance an animal or character can move in one turn   
    
Methods:
* Attack(): Abstract method that returns the Damage of each object based on time based criteria
* Move(): Abstract method that controls the movement of all Animals based on their behavior and the character based on user input
* TakeDamage(): Decrements health by the damage integer provided

## Terrain
Abstract Base Class for all Terrain objects in the world.

## Stick
The weapon object to be wielded by the character
* Damage: The integer amount of Hit points the stick removes in a single attack

## Character
Representation of the user and controlled by user input

Variable:   
* Stick: Stick the player is currently weilding

Methods:   
* Attack(): Called whenever the uses presses the attack button; inflicts the current sticks damage on whatever the character is facing
* Move(): Moves in the direction determined by the user based on character speed


## Animals
Abstract base class for all enemies which inherits from the Animate class.   
  
Variables:   
* AttackSpeed: The amount of time increments required between attacks
* AttackTime: The current number of increments between attacks; resets after an attack or if the character is not in range

## Bear
A member of the Animals class   
* Move(): Returns current Location, as bears do not move


## Wolf
A member of the Animals class     

Variable: 
* EyeContact: Tells if the wolf has spotted the character and should start pursuing

Methods:
* Move(): Determines the direction of the Character and moves toward him if he has spotted the Character


## Squirrel
A member of the Animals class
* Move(): Determines the direction of the Character and moves toward him


## Stump
A member of the terrain class. Holds objects such as a new Stick to be obtained when the Stump is destroyed
* Object: The WorldObject, usually a Stick, to be released when the Stump runs out of Hit points
* HitPoints: The amount of damage the stump must take to be destroyed and release its Object

## Wall
A member of the terrain class.

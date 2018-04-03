# Serialization Design


***

## The save file for the game contains:
1. keyword to make sure it is the correct file (Twisted Treeline)
2. --HS--
3. high scores
4. --PS--
5. the player's stats
6. --WO--
7. the objects in the world


The general save form for world objects is

  * "Type, HP, Dead, X, Y"


With some exceptions for objects such as Wall, which will be formatted as

  * "Type, X, Y"

## Key

 * _Type_ is the keyword denoting the specific type of object
 * _HP_ is value for the object's current HP
 * _X_ and _Y_ are the values for the object's position

Each separate data entry is placed on its own line in the file, so that each data entry will be separated by a new line character

Separate sections of the save file will be denoted by a --AA-- with a specific code in the dashes

[Unit Tests](https://github.com/ACA-RSS/ACA-Bloop/blob/master/Model/SaveLoadTest.cs)

[Game Controller](https://github.com/ACA-RSS/ACA-Bloop/blob/master/Model/GameController.cs)


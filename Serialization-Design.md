# Serialization Design


The save file for the game contains:
1. string to make sure it is the correct file
2. high scores
3. the player's stats
4. the objects in the world




for stats for world objects, the general form is 
  "Type, HP, Dead, X, Y"

## Key
### **Type** is the keyword denoting the specific type of object
### **HP** is value for the object's current HP
### **X** and **Y** are the values for the object's position

each separate data entry is placed on its own line in the file

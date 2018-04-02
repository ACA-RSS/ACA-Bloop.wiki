# Game Specification  

## Game Overview   

***   
This game design document describes the details for a windows based 2D maze game that combines both action and adventure into a simple maze running design.

The game (named Twisted Treeline) is made for a more social/casual style of play. Its simple mechanics and straightforward objectives provide a lot if simple fun.


## Game details   

***   

### Characters

1. Jackie 
2. Wolves
3. Bears
4. Squirrels

### Story

-You are a twelve year old child who is completely sure that aliens exist. You believe that you can communicate with them if you only find the right tools, and you're pretty convinced that the odd glowing objects you've been finding in the forest behind your house might do the trick. You've tried to convince all your friends about the extraterrestrial visitors, but no one has believed you.

There seems to be only one way to prove that you are right: Collect all the glowing, star-like objects and talk to the aliens.

-With this goal set, you face the entrance to the forest with only a large stick, determination, and hopefully your wits about you. But the woods might just hold a bit more adventure than you were hoping for. 
### Game Play   

### Game Controls

The game will utilize the WASD keys for movement. They will move the character up, left, down, and right, respectively. The space bar will be used both for combat with enemies, and to interact with collectibles in the map.

### Point System 

Points are awarded based on success in combat, star collection, and completing levels. Points for defeating wildlife vary by animal, with bears being worth 15 points, wolves 10, and squirrels 5. Each star found is worth 100 points, and each level fully completed is 500. 

### Difficulty levels

There will be 3 difficulty levels, easy, medium, and hard. Harder levels will give the enemy creatures better stats to make them harder to kill, but will also make them worth more points.

### Cheat Mode

For cheat mode, the enemies' attacks will be turned off. They will still maintain their movement capabilities, but they will not be able to damage the user. If cheat mode is turned on, the number of points each object is worth will be drastically reduced, for high scoring's sake.
  
### Levels   

The game contains five total levels with a boss fight at the end of the fifth level. Each level contains a new maze which increases in difficulty with each increase in level. New wildlife and terrain obstacles are introduced on some levels, and the number and difficulty of animals increases with each level. 

### Computer AI

using Amazon.ArtifialIntelligence;

### 

### Technical Aspects  

The game runs on a Windows 10 platform, utilizes a GUI interface run by C#, and works on a 1440x900 display. The game starts up with a title screen containing 'New Game' and 'Load Current Game' options, an About button which supplies a game description and developer information, and a Help screen with game play instructions. 

## Sketch   
![](http://i67.tinypic.com/2a9dwz6.jpg)
## Features   

### C-Level
* Title Screen
* About Screen
* High Score Screen
* Difficulty Levels
* Sound Effects
* Cheat Mode
* Help Screen
* Game Save/Load
* Turn-by-turn Play
### B-Level
* Live Action Play
### A-Level
* Multi-screen Mazes
### Bonus
* Character selection
* Level Designer
* Multiple Levels
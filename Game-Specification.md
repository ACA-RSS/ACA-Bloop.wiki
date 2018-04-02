# Game Specification  

## Game Overview   

***   
This game design document describes the details for a windows 2D maze game that combines both action and adventure into a simple maze running design.

The game (named Twisted Treeline) is made for a more social/casual style of play. Its simple mechanics and straightforward objectives provide a lot if simple fun.


## Game details   

***   

### Characters

1. Jackie 
2. Wolves
3. Bears
4. Squirrels

### Story

### Game Play   

The user starts a new game by pressing the 'New Game' button on the Title Screen, choosing their difficulty level, and then selecting their character. Each level takes place in a forest and contains a maze, malicious wildlife, and thee stars which must be collected to advance to the next level. You can move up, down, left, or right to the edge of the screen to load the next screen or reach the end of the maze in that direction. The goal for each level is to defeat as many animals as possible, find and collect all three stars, and then return to the beginning of the level without losing all health. Throughout the game, there are possibilities to restore health and upgrade your stick. 

### Point System 

Points are awarded based on success in combat, star collection, and completing levels. Points for defeating wildlife vary by animal, with bears being worth 15 points, wolves 10, and squirrels 5. Each star found is worth 100 points, and each level fully completed is 500. 
  
### Levels   

The game contains five total levels with a boss fight at the end of the fifth level. Each level contains a new maze which increases in difficulty with each increase in level. New wildlife and terrain obstacles are introduced on some levels, and the number and difficulty of animals increases with each level. 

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
# Game Specification  

## Game Overview   

***   
This game design document describes the details for a windows based 2D maze game that combines both action and adventure into a simple maze running design.

The game (named Twisted Treeline) is made for a more social/casual style of play. Its simple mechanics and straightforward objectives provide a lot if simple fun.


## Game details   

***   

### Characters

1. Scotty/Sue 
2. Wolves
3. Bears
4. Squirrels

### Story

You are a twelve year old child who is completely sure that aliens exist. You believe that you can communicate with them if you only find the right tools, and you're pretty convinced that the odd glowing objects you've been finding in the forest behind your house might do the trick. You've tried to convince all your friends about the extraterrestrial visitors, but no one has believed you.

There seems to be only one way to prove that you are right: Collect all the glowing, star-like objects and talk to the aliens.

With this goal set, you face the entrance to the forest with only a large stick, determination, and hopefully your wits about you. But the woods might just hold a bit more adventure than you were hoping for. 

### Mockup

![](http://i67.tinypic.com/2a9dwz6.jpg)


### Game Play   

### Game Controls

The game will utilize the WASD keys for movement. They will move the character up, left, down, and right, respectively. The space bar will be used both for combat with enemies, and to interact with collectibles in the map.

### Point System 

Points are awarded based on success in combat, star collection, and completing levels, and vary by the difficulty level chosen. For the easy level, points given for defeating wildlife are a baseline value and vary by animal, with bears being worth 15 points, wolves 10, and squirrels 5. Each star found is worth 100 points, and each level fully completed is 500. For other difficulty levels, these values are multiplied by increments of one half; for the 'medium' level, each of these is worth 1.5 times more, and the 'hard' settings is worth twice the baseline. Cheat mode removes all points earned for defeating wildlife and halves the points for collecting stars and finishing levels.

### Difficulty levels

There will be 4 difficulty levels: cheat mode, easy, medium, and hard. Harder levels will give the enemy creatures better stats to make them harder to kill, but will also make them worth more points.

### Cheat Mode

For cheat mode, the enemies' attacks will be turned off. They will still maintain their movement capabilities, but they will not be able to damage the user. If cheat mode is turned on, the number of points each object is worth will be drastically reduced, for high scoring's sake.
  
### Levels   

The game contains five total levels with a boss fight at the end of the fifth level in the form of a large pack of bears. Each level contains a new maze which increases in difficulty with each increase in level, with more animals in the way of the stars, more dead ends, and more complex mazes. New wildlife and terrain obstacles are introduced on some levels, and the number and difficulty of animals increases with each level. Wolves, which track the player, are introduced on Level 2. Stumps containing new objects and squirrels are introduced on Level 3. The objective of each level is to collect all three stars and return to your starting point.

### Computer AI


The various enemies in the game will attack based on timers. The player will attack by entering a certain range and facing the enemy. At this point the enemy's timer will begin, and the player will have a certain amount of time to attack before the enemy's timer makes the enemy attack


For movement, the bears in the world will not be allowed to move from the location they are placed. Wolves will chase the player, but only if the player comes in eyesight of the wolf (which would be coming on the same Y-Axis as the wolf without a wall in between them). Squirrels are hidden in world objects such as stumps. As soon as the world object they are hiding in is destroyed, the squirrels will charge furiously and ferociously after the player.

### 

### Technical Aspects  

The game runs on a Windows 10 platform, utilizes a GUI interface run by C#, and works on a 1440x900 display. The game starts up with a title screen containing 'New Game' and 'Load Current Game' options, an About button which supplies a game description and developer information, and a Help screen with game play instructions. 


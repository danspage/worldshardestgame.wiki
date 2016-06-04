# Example map
## level_1.txt
    00000000000000000000
    00000000000000000000
    00000000000000000000
    00000000000000000000
    00000000000000113330
    02220111111111103330
    02220111111111103330
    02220111111111103330
    02220111111111103330
    02221100000000000000
    00000000000000000000
    00000000000000000000
    00000000000000000000
    00000000000000000000
    00000000000000000000
    
    Format: x-y-x1,y1-x2,y2-speed-move_left_first-move_vertically
    IMPORTANT: x2 >= x1 and y2 >= y1
    
    14 - 5 - 5,5 - 13,5 - 2.25 - true - false
    14 - 7 - 5,7 - 13,7 - 2.25 - true - false
    5 - 6 - 5,6 - 13,6 - 2.25 - false - false
    5 - 8 - 5,8 - 13,8 - 2.25 - false - false
## level_1.properties
    #Level 1 properties
    spawn_point=2,7
    level_id=1
    level_title="You don't know what\nyou'rthe mape getting into."
    coins=8.5,8 - 8.5,9
# Creating a new map
## Basic setup
To create a new level, go to net/thedanpage/worldshardestgame/resources/maps and make 2 new files, called **level_(number).txt** and **level_(number).properties**.
## Tiles
Lines 1-15 of the text file determine the tiles of the map. It is important to know that the map is 16 tall and 20 tiles wide. On each line, you must use 16 numbers, 0-4 to draw the row of tiles.<br>
**0. Background<br>**
**1. Floor tile<br>**
**2. Checkpoint** NOTE: These are not implemented yet, but will still be drawn to the screen. It is ideal to use these as a spawn area for visual purposes.<br>**
**3. Goal<br>**
If you take another look back at the example map, you'll notice that 0 is the background and 1 is the floor tile. 2 is the spawn area, where the player starts, and 3 is the end, where if you collect of the coins and go to it, you will be brought to the next level. If no files for the next level are found, an empty map will be loaded.
## Blue dots
These are those annoying blue dots that you have to avoid in the game. Again, refer back to the example map. Lines 20 and after are used for creating these annoying blue dots, and lines 16-19 are unused, so you can do whatever you want with them. The format for creating dots is:<br>
`x-y-x1,y1-x2,y2-speed-moveto_pos1_first-move_vertically`<br>
**x**: The x coordinate of the dot's starting position.<br>
**y**: The y coordinate of the dot's starting position.<br>
**x1,y1**: The first point that the dot will move to and from. IMPORTANT: These coordinates must be smaller than the coordinates in position 2.<br>
**x2,y2**: The second point that the dot will move to and from. IMPORTANT: These coordinates must be bigger than the coordinates in position 1.<br>
**speed**: How fast the dot will be moving. This number can be a decimal, and 1 is the default speed (1 pixel per game tick).<br>
**moveto_pos1_first**: Whether the dot will start moving to x1,y1 first. This is either true or false, and if it is false, the dot will start moving to x2,y2 first.<br>
**move_vertically: Right now, only vertical or horizontal movement is supported. This is either true or false. If it is true, it will move straight up and down, and if it is false it will move straight left and right.<br>**
Let's look at the first dot in **level_1.txt**:<br>
`14 - 5 - 5,5 - 13,5 - 2.25 - true - false`<br>
The dot's starting position is 14,5. Position 1 is 5,5 and position 2 is 13,5. Its speed is 2.25, and it is set to move to position 1 (5,5) first. Vertical movement is set to false, so it will be moving horizontally.
## Coins
To continue on to the next level, the player most collect all of the coins in the level, represented by yellow circles. If there are no coins in a level, then the player is simply able to continue on. Unlike the blue dots, the coins are listed in the **level_(number).properties** file. The format is simple: `x,y`, where multiple coins are separated by a dash. A valid example of this is `9.5,6.5 - 9.5,7.5`. If you do not want your level to contain coins, **do not include the coins property** in the properties file. If the property is blank, the game will error. You can put as many spaces as you please in between the coins.
##Level properties
These are stored in the **level_(number).properties** file. Unlike the coins however, these properties are required.<br>
**spawn_point**: The format is `x,y` and must be only whole numbers. This is where the player spawns when the level starts.<br>
**level_id**: The number of your level.<br>
**level_title**: The message that is displayed before the level starts. "\n" is used for a newline.
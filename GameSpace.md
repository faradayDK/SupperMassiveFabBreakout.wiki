
### void update
This part of GameSpace is divided into 6 levels. Depending on a level, void update will run different code.  
Zero level represents main menu. When player just starts the application, he is given by 2 options – start the game or exit. 2 if-statements are made to detect if mouse is located in certain location and it clicks. So if mouse clicks in the area where the message “start new game”  will be rendered, level becomes 1 and the code under zero level is not running anymore, it goes to the level 1. If mouse clicks in the area where message “exit the game” will be rendered, the program closes the application by the function”System.exit(0)”.

Level 1 is the level where the game is running, and it is the most important part of void update, as all processes connected with game are running here. 

First of all, when the game starts, it makes ball and buffs move.  Ball starts to fly in the game jumping of the walls, buffs start to fall infinitely until they are teleported upper (the principle of buff’s work is described in Buff class). Then, 3 if statements are implemented to make it possible to control player. If-statement just checks if the left or right key is pressed, and if so, it accelerates the player, moving it right or left depending on a key. If the key was released, the resetSpeed() function is called to make the player stop when player releases the key.
Then, second if statement detects if player and ball collide. Ball.Collision(player) method was put inside if-statement brackets as this method returns a Boolean type, true if collision happened, false if not. If collision happened, ball jumps off the player (ball.fliesDown = !ball.fliesDown) and then it calculates the angle of ball’s fly depending of player state when ball and player collided ( it is described better in Ball class)
The following if-statement detects if ball collides with bricks. Ball.Collision() method is used for this method. It compares coordinates of every brick with ball’s coordinates, and if they are in range, collision happens. Brick destroys(bricks[j].ReduceLife()), score grows up(dcore.Add(1). However, it’s not over about this if statement. If the collision happened, the program creates 2 random numbers: ifBuff(serves for adding 100 to score) and ifBuffLive (for adding +1 life). randInt() method is used for creating them. These 2 variables serve for simulating the probability. Then 2 another if-statements serve for creating buffs. So let’s imagine that collision happened. Right after that the program randomly creates a variable in the range from 1 to 10. Then, it checks if this number equals 3 (for example) and if so, it generates the buff that will fall from collided brick. This code makes the probability of 1/10 that buff will fall from the brick. The same story with Life Buff, just the probability is much smaller. 

Then, 2 if-statements are used to detect if player collected the buffs. If player is in range of buff, the program detects it, adding +100 to score or +1 to life depending on the type of buff, and calls the function Collected() which removes the buff from the game window. 

Another if statement tracks the position of the ball, and if it is lower than player, that means that player lost the ball and one life. It subtracts 1 from lives and makes the level be equaled to 2. (will be explained later).  
The last if-statement in this level serves for calling the pause during the game. Thus, if player has pressed ESC button, level becomes 3.

Level 2 is not actually in void update as it doesn’t have any special functions, but it still counts as a level, so it will be described very shortly here. It serves for making a small pause after the player lost one life. If shows a picture that says “you have lost 1 life, get prepared” and counts -1,2,3 and then throws player back into the game.  Will be described in details in “void render” page.

Level 3 is a pause level. It gives 2 possibilities to the player: resume the game or go to main menu ( level 0). The same as in zero level, it just tracks the mouse, and if mouse was clicked in the specific area it throws player to ether 1 level (game) or 0 level (main menu). Else, if player have pressed ESC again, it also throws him/her back to the game. 

Level 4 is called if player loses all the lives and basically loses the game. It gives 2 options to the player – start a new game or go to main menu.  Whatever the player chooses, the program resets everything in the game, meaning the score of the ball, score,  bricks, etc, to make it possible to start a new one. 
 Level 5 works the same as level 4, and it runs if player have won the game. It gives the same options as level 4. The only difference is that it shows another background picture. 

Except these levels, there are also few small if-statements in the void update. One of them counts destroyed bricks, and if all bricks are destroyed, the level becomes 5 (winning condition). Another if statement serves for tracking the delay of Timer class and change the pictures for the level 2. The last if-statement tracks the number of lifes, and if they are equaled to “0” , level becomes 4 (loosing condition) and all the game resets.

### void render
The void render is also divided into six sections.

**Section 1. Main menu.**
In order to navigate in 2d space and start game, it is necessary to have main menu, which has been implemented as an image with two "buttons" - New game and Exit. Thus, in first section there are three images - background for main menu, _New game_ text and _Exit_ text. When the _New game_ is clicked, the text section is loaded.

**Section 2. Game.**
When Game starts, player has the opportunity to see the grid of bricks, white ball, which is moving towards the _player_, as well as score in the left side of the screen and lives in the right side of te screen. Everything is displayed on the background.

**Section 3. Condition if player lost a live.**
If player has lost his life, a sequence of images is displayed, such as background image with text "You have lost your life", score and lifes. Then the timer starts. Each second it displayes another image, which differs only by the amount of seconds. It starts from 3, then 2 and finally 1. When timer has finished working, game continues.

**Section 4. In-game (pause) menu**
If player needs to stop a game for a while, he can press Esc button and in-game menu will popup. It consists of two images - background and the image with the text itself. It gives the opportunity to continue the game or to return to main menu.

**Section 5. If lost game condition.**
If player lost all three lives, the game is lost. Thus, a background image is displayed as well as the image with the text, that explaines, that game is lost, shows the score and gives the opportunity to start new game of rn to main menu.

**Section 6. If won game condition.**
If player won the game, a background image with the text image appears on the screen, explaining, that game has been won, showing score and giving the opportunity to start new game or return to main menu.
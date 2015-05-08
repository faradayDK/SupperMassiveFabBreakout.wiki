In order to make game more interesting and entertaining, it has been decided to implement buffs in a game. There are two types of buff: _buff_Score_, which, if collected, add 100 to score; and _buff_Live_, which, if collected, give a player additional life, if he has less than three lifes. Also, in the constructor there are x and y values for the buffs. _X_ and _Y_ values are takes from the brick, from which buff will fall with the use of _GetX()_ and _GetY()_ methods. 

### Public void moveBuff
Buffs are made such way, that from the beginning of the game they spawn in the place (1000,1000) and constantly fall down (function moveBuff makes buff add to y 3pixels each frame). It does not depend, where the buff is located, it will always fall down with the same speed with the same _x_ position.

### Public void Spawn
If there is collision with ball and brick (other cases are described in _GameSpace_ class), the buff of the specific type, depending on which if statement works, is relocated to the _x_ and _y_ coordinates, received from _GetX()_ and _GetY()_. At the same time, this function makes boolean _collected_ false, which will be used in the next stages.

### Public boolean GetCollected
This boolean is used to check, whether buff has been collected or not. Depending on the result, it will return boolean _collected_ as true or false.

### Public void Collected
If _GetCollected _shows, that the buff has been collected by the player, method _Collected_ makes boolean _collected_ to be true.

### Public void Display
Void display is used for displaying the image of the buff, so it becomes visible for the player. It has one condition in order to start woeking - the boolean _collected_ has to be false. It means, that player has not catched it yet and the buff is still falling. If the player does not catch it, than it just fall down out of the screen. If player catches it, the display method stops working.

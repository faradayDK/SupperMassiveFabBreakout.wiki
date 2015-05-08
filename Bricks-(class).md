This class is responsible for creating a single brick, as well, as creating the grid of bricks.

Inside the brick-object are stored variables:
* Life
* Type
* x and y position of brick
* the size of the brick (width and height)
* the conditional that tracks whether the brick was destroyed

The type of the brick and life is tightly connected -> the less life the brick has, the lower type it has. Type used to show how break the brick is : 
* type 3 (life = 3) is a full brick 
* type 2 (life = 2) is a slghtly broken brick
* type 1 (life = 1) is a broken brick
* when life is equal to 0 -> brick is destroyed.

Methods:
* In the constructor method ** Brick(float x, float y, int type)** the application assign the possition and type. Meanwhile, he brick becomes "non-destroyed". 
* The method ** Brick[] Spawn (int amount , float startX, float startY) ** returns the array of bricks that together make a box-shaped grid of bricks. Method calculates the place for each new brick in this grid. Moreover, Spawn assignes new type to each new line of bricks (type repeats each three lines).
* As most of the variables are protected, the Brick class has several Getters for the position and type, as well as, one setter for _destoyed_ boolean -> which changed the boolean to true when the meathod is called.
* It aslo has method for substracting one life from the brick object and method that tracks whether the brick still has lives, if brick doesn't has lifes , it calles for the setter method GtDestroyed().
* It has a ** Brick[] Reset(int amount , float startX, float startY) ** method, it calls the Spawn method that returnt the new grid of bricks. This method is used when game stops (whether the player won it or lost it, or just restarted the level). It's makes teh same job as the Spawn and it's called RESET so other programmers can understand what is happening in the code when they see the call for this method.


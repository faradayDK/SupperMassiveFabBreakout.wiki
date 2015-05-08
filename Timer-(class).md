This class is served to make a small timer. This timer is based on frame change speed of our game, so it doesn’t work as real timer, it just serves for making delay in the game at some point, thus we don’t need real seconds. Each timer takes 2 variables for initializing - time and delay. Time represents how long one “second” of timer will last.
Delay determines the amount of ""seconds" the timer should count. It counts in descending order. 

The main function of this class is Start(). When this method is called, it starts to count down the time variable, -1 every frame. When time reaches “0” substrates 1 from delay. When delay reaches “0” timer stops working.  Thus, when method Start() is called, the program can track the delay variable from Timer class, and if the delay was set to 3 ( for example) when the timer was initialized, it will show 3…2…1..0. 

ResetTime.() is used to reset the time variable when it reached 0. It only server to make timer work properly.  GetDelay() serves for tracking the delay. 

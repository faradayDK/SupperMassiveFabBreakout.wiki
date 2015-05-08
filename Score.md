Class score is responsible for the proper count of score. For each collision of ball with the bricks, integer score raises by one. The visual representation of a score consists of four images, which are from the very beginning initialized as zero. At the same time the string “Score” is also displayed in this class. The integer to be displayed is strongly connected to the value of score. In other words, if score is equal to 5, then the fourth image shows number five. However, it gets harder, when score becomes bigger then 9. 

### ### Public void Add.
This method is used exactly for calculating the score and thus making it clear, which images to display. As it has been stated before, it is pretty simple with the fourth image, however, a correlation between fourth and third or third and second may seem problematic, thus, a for-loop has been created. It  takes each digit of the score and divides it by 1000, 100 and 10 respectively. Such for-loop helps to decompose a number fro, for example, 5781 to four separate digits 5, 7, 8 and 1. At the same time if statements checks, whether there is a reminder if number was divided by 10. If there is no reminder, the number is zero. If there is reminder, it checks, which number exactly it is by (GERMANS PART WITH SCORE COUNTING MODULO).

### Public void Display.
Displays all score images according to the value, assigned to score in void Add. Word “score” and the score itself are displayed on the specific x and y coordinates with some intervals to have them differ only in x value, but have y the same.

### Public void Reset.
When the game is won or lost or started from the beginning, it is important to have all game functions being reset, so that the game is really new and has no history from previous tries. This is why there is a function Reset, which sets all score to zero and makes each digit zero, thus only zero images are displayed.

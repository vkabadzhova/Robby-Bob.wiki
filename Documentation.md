It's pretty easy and intuitive actually - it's a single directory and all needed for the Arduino is there.

There are three files:
- [robob.ino](https://github.com/vkabadzhova/Robby-Bob/blob/main/robob/robob.ino)
- [robob_movement.h](https://github.com/vkabadzhova/Robby-Bob/blob/main/robob/robob_movement.h)
- [tic_tac_toe_mechanics.h](https://github.com/vkabadzhova/Robby-Bob/blob/main/robob/tic_tac_toe_mechanics.h)

Robob's Movement Theory of Relativity
---------------------
### robob_movement.h
The principle is really easy - there are hardcoded positions of the buttons, so every time Robob has to push a button he moves to this position. The positions are enumerated from one to nine, counting from uppermost left button through the uppermost right and finishing with the bottom right, as follows:

|  1  |  2  |  3  |
| --- | ----| --- |
|  4  |  5  |  6  |
|  7  |  8  |  9  |

Robob's Mind Theory
---------------------
### tic_tac_toe_mechanics.h
The tic tac toe board is a 3x3 matrix. The algorithm works by blocking the player's moves by having all the possible variations of how the player could win. It has some randomness included in order to not win every single time :smiley:. However, the seed is a reading from an ungrounded analog signal, if you want it to win every time - ground the analog pin and you'll have a tic tac toe teacher. 


### robob.ino
When the tic tac toe algorithm decide where should the computer place its turn, it makes the robot move to the corresponding possition
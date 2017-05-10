# The Classic Game on Pong!

The project implements the Pong Game. The code runs on the Arduino UNO board that uses an RGB matrix to visualize the game. For interacting with the game, it's provided to the users a controller each one with two push buttons.

# User Requirements

The project shall realize a simulation of the Pong Game. This simple “tennis like” game features two paddles and a ball, the goal is to defeat the opponent by being the first one to gain 5 points. A player gets a point once the opponent misses a ball.

The game must be played with two human players, so it shall be provided to each player a pad in order to control the movements of the paddle. The possible directions must be two: one at the left of the paddle and the last one on its right. It shall be provided an acceleration to the paddle by moving it in the same direction without releasing the button. This acceleration will reflect its behavior when the paddle hits the ball, indeed the velocity of the ball must be proportional to the velocity of the paddle in case of impact. The direction of the ball after a hit shall be influenced by which point of the paddle hits the ball.
The dynamic of the game must be visualized on a RGB matrix. Also, it must be visualized dynamically the points done from each player. When a player gains the score to win, the match must be interrupted and it must be visualized on the matrix the name of the winner.

# Functional Requirements

The project code runs on the Arduino UNO board. Due to this, the code has been written in C++ language. Besides, the matrix used to visualized the game is the Adafruit RGB 32x32. In the implementation, must be taken into account the combination of the two devices. Indeed, Arduino UNO provides a small amount of SRAM (2K) and vice-versa, the Adafruit matrix occupies an high amount of memory (1600 byte) with the respect to the available memory of the board. So, the code must be very efficient in order to avoid the possibility of running out of memory.
The input commands of the two players are taken from two pads. These game controllers are realized with buttons that switches the voltage with two possibile values (0V and 5V) to Arduino pins. These are protected with some pull-up circuits.
The application will run on the Arduino board without the support of an operating system, so it shall be needed a way to simulate a scheduling in order to guarantee different speeds among the paddles and the ball.
Paddles can be visualized on the matrix with a line of leds turned on. Also the ball could be reppresented like a led turned on. A goal can be done only if the ball goes after the x-coordinate where the paddle is set.
Handling the direction of the ball according to the point of the impact with the paddle is limited from the use of the resolution of RGB matrix. Indeed, in order to have also a good dynamic the ball can have only the direction of cardinal points. (N, S, E, O, NE, NO, SE, SO).
Welcome to the Connect4-with-Wireless-Controller wiki!

This device will include a wireless controller to control the Connect 4 game and a 8x8 LED matrix to control the game. The wireless controller is just a joystick that you can move left and right to control which slot you are selecting and you can press down on the joystick to confirm the slot and drop the piece down. Note that Connect 4 uses a 7x7 grid so the last column isn't a selectable slot and the first row is just used to let the user know which slot they are selecting. Player 1's pieces are represented with the solid color while Player 2's pieces are represented with the blinking light. This feature was implemented as there are no bicolor LED matrixes that are cheap and power efficient. The game is played until either someone wins or the board is full. If someone wins it will show the winning pieces and the player that won then reset the board and start again with the loser starting first this time. If the board is full then it will clear the entire board and start again.

The materials used for this include:
* 3x Arduino Unos (1 is only used as a 5v power source for the LED matrix)
* 1x 4-pin Joystick
* 1x 433 Mhz RF Transmitter Wireless Module
* 1x 433 Mhz RF Receiver Wireless Module
* 1x 8x8 LED Matrix Generic Module
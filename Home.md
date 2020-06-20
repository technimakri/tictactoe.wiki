# Instructions

## Game options
Menu commands: start, exit

Player commands: user, easy, medium, hard.

When asked for input, start the game by combining the start command with two of the user commands. E.g for one user player and one hard AI: `start user hard`. To terminate the program only requires `exit`.

## Playing the game
The grid is arranged in a 3x3 shape with underscores representing empty spaces. Each space has a dedicated coordinate. The first coordinate number represents the column number from 1 to 3, left to right. The second represents the row, 1 to 3, *bottom to top* (as per project requirements). See the below for examples:

(1, 3) (2, 3) (3, 3)

(1, 2) (2, 2) (3, 2)

(1, 1) (2, 1) (3, 1)

The coordinates should be entered as two numbers separated by white-space. Incorrect inputs will return an error message in the console. The first player will move as 'X'. Play continues until a winner or draw has been found. The 'hard' mode AI is actually unbeatable, it will always return a draw or win.




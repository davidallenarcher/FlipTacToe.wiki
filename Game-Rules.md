# Components
* 4x4 Gameboard
* 16 two sided pieces
    * 8 for each player
# End Game Conditions
## Tie conditions
If after both players have played all 16 of their combined pieces there is no winner then the game is tied.
* It is possible for the game to end in a draw where neither player wins or both players win
## Win condition
A player wins if they have three immovable pieces with the same shown face on the board adjacent to each other in a line.
* The three adjacent pieces must show the same face
* The three pieces must be in a straight line, not in an "L" shape 
* A piece is immovable if the piece has no empty orthogonal adjacent spaces
* It is possible for a player to lock their opponent into a winning state
# Gameplay Loop
1. The current player flips on of the opponents pieces on the board to an empty orthogonal adjacent space on the board.
    * If there are no opponent pieces on the board with an empty orthogonal adjacent space available this step is skipped.
    * This step is automatically skipped on the first turn as the opponent has not places any pieces yet.
    * Check for end game conditions
2. The current player places one of their own reserved pieces, with either of the two faces facing away from the board, onto one of the available spaces on the board.
    * Check for end game conditions
3. The opponent now takes their turn starting at step 1.
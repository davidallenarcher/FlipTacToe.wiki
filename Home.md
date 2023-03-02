# Flip Tac Toe
## Game Design Document
### Game Rules
#### Components
* 4x4 Gameboard
* 16 two sided pieces
    * 8 for each player
#### End Game Conditions
##### Tie conditions
If after both players have played all 16 of their combined pieces there is no winner then the game is tied.
* It is possible for the game to end in a draw where neither player wins or both players win
##### Win condition
A player wins if they have three immovable pieces with the same shown face on the board adjacent to each other in a line.
* The three adjacent pieces must show the same face
* The three pieces must be in a straight line, not in an "L" shape 
* A piece is immovable if the piece has no empty orthogonal adjacent spaces
* It is possible for a player to lock their opponent into a winning state
#### Gameplay Loop
1. The current player flips on of the opponents pieces on the board to an empty orthogonal adjacent space on the board.
    * If there are no opponent pieces on the board with an empty orthogonal adjacent space available this step is skipped.
    * This step is automatically skipped on the first turn as the opponent has not places any pieces yet.
    * Check for end game conditions
2. The current player places one of their own reserved pieces, with either of the two faces facing away from the board, onto one of the available spaces on the board.
    * Check for end game conditions
3. The opponent now takes their turn starting at step 1.


### Development Phases
#### I - Local 2 Player Game
This is MVP for the game
1. FlipTacToeGamePhase
2. FlipTacToeFace
3. FlipTacToePiece
4. FlipTacToeBoard
5. FlipTacGameModeBase
6. FlipTacGameStateBase
7. FlipTacPlayerPawn
8. FlipTacPlayerController
#### II - Pause Menu
1. "Restart Game" option
#### III - Main Menu
1. “Start Game” option
2. Pause menu: Add “Exit to Main Menu” option
#### IV - Network 2 Player Game
1. 
2. Main Menu: Change “Start Game” option to “Local 2 Player Game”
3. Main Menu: Add “Network 2 Player Game” option
#### V - Animations
1. Piece Flipping
2. Board Lid Opening and Closing
3. Main Menu: Intro Sequence
#### VI - Local AI Game
1. 
### Enums
#### FlipTacToeFace:Enum
1. Heads
2. Tails
#### FlipTacToeGamePhase:Enum
1. SelectPieceToFlip
2. SelectAdjacentSpaceToFlipInto
3. SelectEmptySpaceToPlacePiece
4. Tie
5. Player1Wins
6. Player2Wins
### Structs
#### FlipTacToeCoordinate:Struct
* Column:int32
* Row:int32
#### FlipTacToeTriple:Struct
* Coordinate0:FlipTacToeCoordinate
* Coordinate1:FlipTacToeCoordinate
* Coordinate2:FlipTacToeCoordinate
### Actors
#### AFlipTacToePiece:AActor
* GetShownFace():FlipTacToeFace
* IsHeadsUP():bool
* GetPlayerIndex():int32
#### AFlipTacToeBoard:AActor
* FlipTacToePiece[16]
* GetPieceAt(Coordinate:FlipTacToeCoordinate):FlipTacToePiece
* GetEmptyAdjacentSpaces(Coordinate:FlipTacToeCoordinate):FlipTacToeCoordinate[]
* GetEmptySpaces():FlipTacToeCoordinate[]
* PlacePieceAt(Destination:FlipTacToeCoordinate, PlayerIndex: int32, ShowFace: FlipTacToeFace):void
* FlipPiece(Source:FlipTacToeCoordinate, Destination:FlipTacToeCoordinate):void
#### AFlipTacToeGameMode:AGameModeBase
* 
#### AFlipTacToeGameState:AGameStateBase
* CurrentPhase:FlipTacToeGamePhase
* CurrentPlayer:int32
#### AFlipTacToePawn: APawn
* 
#### FlipTacToeController: APlayerController
* 


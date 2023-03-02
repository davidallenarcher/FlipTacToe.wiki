# Flip Tac Toe
## Game Design Document
### Development Roadmap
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


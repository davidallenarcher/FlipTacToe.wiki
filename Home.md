# Flip Tac Toe
## Game Design Document
### Development Phases
#### I - Local 2 Player Game
1. FlipTacToeGamePhase
2. FlipTacToeFace
3. FlipTacToePiece
4. FlipTacToeBoard
5. Custom GameModeBase
6. Custom GameStateBase
7. Custom Player Pawn
8. Custom Player Controller
#### II - Pause Menu
Restart Game option
III - Main Menu
“Start Game” option
Pause menu: Add “Exit to Main Menu” option
IV - Network 2 Player Game


Main Menu: Change “Start Game” option to “Local 2 Player Game”
Main Menu: Add “Network 2 Player Game” option
V - Local AI Game


### Enums
FlipTacToeFace:Enum
Heads
Tails
FlipTacToeGamePhase:Enum
SelectPieceToFlip
SelectAdjacentSpaceToFlipInto
SelectEmptySpaceToPlacePiece
Tie
Player1Wins
Player2Wins
### Structs
FlipTacToeCoordinate:Struct
Column:int32
Row:int32
FlipTacToeTriple:Struct
Coordinate0:FlipTacToeCoordinate
Coordinate1:FlipTacToeCoordinate
Coordinate2:FlipTacToeCoordinate
### Actors
AFlipTacToePiece:AActor
GetShownFace():FlipTacToeFace
IsHeadsUP():bool
GetPlayerIndex():int32
AFlipTacToeBoard:AActor
FlipTacToePiece[16]
GetPieceAt(Coordinate:FlipTacToeCoordinate):FlipTacToePiece
GetEmptyAdjacentSpaces(Coordinate:FlipTacToeCoordinate):FlipTacToeCoordinate[]
GetEmptySpaces():FlipTacToeCoordinate[]
PlacePieceAt(Destination:FlipTacToeCoordinate, PlayerIndex: int32, ShowFace: FlipTacToeFace):void
FlipPiece(Source:FlipTacToeCoordinate, Destination:FlipTacToeCoordinate):void
AFlipTacToeGameMode:AGameModeBase


AFlipTacToeGameState:AGameStateBase
CurrentPhase:FlipTacToeGamePhase
CurrentPlayer:int32
AFlipTacToePawn: APawn


FlipTacToeController: APlayerController



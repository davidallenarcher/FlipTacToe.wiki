# Flip Tac Toe
## Game Design Document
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


# Game Manager

The Game Manager module is the gateway to access, create, or modify a Quoridor game. It needs to gracefully handle concurrent usage, and have a usable API for the system. 

# API
`CreateGame(Owner) (Game, error)`
Create a game with at least one player. 

`GetGame(Id) (Game, error)`
Any information about the game should come from this method. The return gamed could be then queried for more detailed information (winner, turn, etc.)

`JoinGame(GameId, PlayerId) (Game, error)`
Join a non-started game with the player. Returns the Game, or an error if the game cannot be joined. 

`StartGame(GameId) (Game, error)`
Set the current time as the Game's start time, and disable it from more players joining it. Returns the game, or an error if the game could not be started. 

`MovePawn(Id, Position) (Game, error)`
Moves the pawn to the supplied position. Returns the new game state, or an error (the move was illegal, game doesn't exist, etc).

`PlaceBarrier(Id, Position) (Game, error)`
Places a barrier to the supplied position. Returns the new game state, or an error (the move was illegal, game doesn't exist, etc).

# Implementation
Go's favorite concurrency tool is the channel, but it works best when communicating across go routines. The game manager doesn't need to communicate across go routines (in this case, across requests), but provide mutual exclusion between two go routines when updating a game. For this reason, the game manager will use a Read-Write mutex, that allows concurrent reads, but provides mutual exclusion for writes. 

The critical section for the game manager needs to be per game, not per module. The game manager won't have a single mutex for each method call, but a pool of mutexes. A portion of the Game Id will serve as the key into the mutex pool. There will be collisions, but the mutex pool can scale accordingly. 

## InMemoryGameManager
Games will be stored in a [UUID]Game map. 

## PersistentGameManager
Games will be retrieved and written to a database. 
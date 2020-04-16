# Game Manager

The Game Manager module is the gateway to access, create, or modify a Quoridor game. It needs to gracefully handle concurrent usage, and have a usable API for the system. 

#API

GetGame(Id) Game
CreateGame({}) Game
AddPlayer(Id) Game
MovePawn(Id, Position) Game
PlaceBarrier(Id, Position) Game


#Implementation

# Quoridor

## Design
Quoridor's board is modeled as a 19x19 grid, where each cell represents a square a pawn can sit on, or a gutter a barrier can fit in. The top left is at (0,0), the bottom right is at 
* Pawns are only valid on cells even coordinates, e.g. (0,0), (0,2), (2, 0)
* Barriers span 3 cells, and cannot start on a cell with two odd co-ordinates. The must start on a cell with an even and odd co-ordinate, e.g. (1, 0), (0, 1), with enough room for three cells.


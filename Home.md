Initial architecture!


Backend API

Game

Validation - all of this is going through the backend for the time being


Letter -> Board: Letter Bank + Grid -> Game: Bag + Rules


Letter - value (i.e. "K")

Board
Letter Bank - unordered group of letters
Grid - letters at coordinates (2d array)
*validate - all of its letters (grouped nicely) - peel or bananagrams
*dump - give the board x letters, get y letters back

should the board signal the server every time a change is made? only significant changes? (needed for picture in picture, but not a must-have)

Game
Bag - all remaining letters to be distributed to boards
Rules - 

*peel distribute - one board successfully peeled, letters go to all boards
*bananagrams - bag empty, one board valid
*request validate 
Copy (or fork) your maze game from yesterday into a new repository.

Think about how you will represent the moving crates. Notice that both the moving crates and the moving player can be on top of either open floors or storage locations in the map. You may find it helpful to keep track of the moving items like the crates and the player separately from the static (unmoving) parts of the map (walls, floors, and storage locations).

Display the storage locations and crates. 3 points
Let the player push crates to new locations. 3 points
Prevent the player from pushing a crate if there is an obstacle beyond it (a wall or another crate). 3 points
Test for whether the player has won (all crates have been placed on top of storage locations). 1 point
 

Further study
Once you've gotten the basic game working, you may wish to add further maps. For example, here is a description of a more challenging map that takes many more moves to complete.

const map = [
   "    WWWWW          ",
   "    W   W          ",
   "    WB  W          ",
   "  WWW  BWW         ",
   "  W  B B W         ",
   "WWW W WW W   WWWWWW",
   "W   W WW WWWWW  OOW",
   "W B  B          OOW",
   "WWWWW WWW WSWW  OOW",
   "    W     WWWWWWWWW",
   "    WWWWWWW        "
]
If you are curious, you may wish to take a look at the computer science research work from University of Alberta on solving sokoban puzzles.

 
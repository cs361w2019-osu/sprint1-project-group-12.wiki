**First User Story**
As a user, I want to be able to place my ships on the board, so that I can set up my board.
**Acceptance Test**
* Check that you can't place the same ship twice.
* Check that ships cannot be placed off the board.
* Check that ships can be placed vertically or horizontally.

**Second User Story**
As a user, I want to be able to select a coordinate on the opponent's board, so that I can try to attack their ships.
**Acceptance Test**
* Check that selecting the correct tile results in the ship getting hit.
* Check that selecting a space that is not part of the ship results in a miss.
* Check that selecting a previously selected space results in an error.

**Third User Story**
As a user, I want the computer to place ships at random coordinates to be able to play against them.
**Acceptance Test**
* Check that ships aren't overlapping.
* Check that there is only one of each kind of ship.
* Check that ships are not going off the board.

**Fourth User Story**
As a user, I want the computer to select a random x,y coordinate so that the computer can try to attack my ships.
**Acceptance Test**
* Check that the coordinates are within the bounds of the board.
* Check that coordinates have not been selected before.
* Check that when coordinates are of one of my ships it makes a hit.
* Check that if the whole ship has been hit that it is sunk.

**Fifth User Story**
As a user, I want the game to end once all of my, or my opponent's ships have been sunk so that there can be a winner.
**Acceptance Test**
* Check that the person who still has ships remain is the winner.
* Check that a winner is only declared when there is one player has no ships.

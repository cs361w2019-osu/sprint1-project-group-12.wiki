**User Story #1**

As a user I want to be able to move my ships on the board so that I can throw off my opponent.

The user will have the ability to move their entire fleet 1 square in a given direction 2 times in a game. However they will only be able to do this after successfully sinking two enemy ships. Ships cannot move on each other and they leave the hit markers behind. 

Tests that show when the movement functionality has been implemented properly:

This will be for testing if the ships can move properly.

|**Input:**   |**Output:**   |  **Did it meet the expected result(Y/N)** |   
|---|---|---|
| click on move left after sinking two enemy ships  |  moves all able ships one space to the left |  Y |
| Click on move left before sinking two enemy ships   |  nothing happens |  Y |
| Click on move right after already moving the fleet twice | nothing happens  |  Y |
| Click on move down after sinking two enemy ships | moves all ships that aren't at an edge down one square| Y |


**User Story #2**

As a user, I want to be able to add a new ship to my fleet that can be placed under other ships. 

A player will be able to place a new ship called a submarine which will be made up of five squares. This ship will be able to be placed underneath other ships. This ship can only be hit by a special weapon called the laser. This ship will have an armored captains quarters same as the destroyer and the battleship.

Tests that show when the battleship feature is working:

|**Input:**   |**Output:**   |  **Did it meet the expected result(Y/N)** |
|---|---|---|
| Clicks to place submarine not overlapping other ships  | Places ship  | Y  |
| Clicks to place submarine underneath another placed ship | Places ship  | Y  |
| Tries to place submarine dangling off the edge of the grid| Returns error and doesn't allow submarine to be placed | Y |
| Tries to place ship so that it overlaps submarine | Places ship  | Y  |
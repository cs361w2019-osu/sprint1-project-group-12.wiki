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

**User Story #3**

As a user, I want to be able to click a help button to prompt me with instructions on how the game works. 

A player will be able to hit a help button which will display how the game works. These instructions will be useful for explaining the way the game was made to work. 

Tests that show when the battleship feature is working:

|**Input:**   |**Output:**   |  **Did it meet the expected result(Y/N)** |
|---|---|---|
| Clicks on X to close help prompt  | Closes prompt  | Y  |
| Clicks on help button | Opens up prompt  | Y  |

**User Story #4**

As a user, I want to be able to hit a ships that are underwater(submarines) as well as the ships on the surface by using a new weapon.

A player will be able to use a new weapon called the laser. This weapon will automatically be switched to once the player has sunk an enemy ship. This laser will allow the player to hit submarines. This laser will also allow users to hit ships that are above submarines and the submarine located on the same square at the same time.

Tests that show when the battleship feature is working:

|**Input:**   |**Output:**   |  **Did it meet the expected result(Y/N)** |
|---|---|---|
| Attacks square with only submarine with laser  | Hits submarine  | Y  |
| Attacks square with only a submarine with bomb | Misses  | Y  |
| Attacks square with a submarine and another ship on top of it with laser| Hits both submarine and the ship | Y |
| Attacks square with a submarine and another ship on top of it with bomb | Hits only ship on top  | Y  |
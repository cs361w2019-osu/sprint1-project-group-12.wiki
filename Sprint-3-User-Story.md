**User Story #1**

As a user I want the ship to have a captains quarters so that I can hit it twice to sink a ship.

Each ship will have a captains quarters that will allow for the user to know when they hit it and give them the chance to hit it again next turn which will result in the ship getting sunk. However, in the case of the minesweeper, the ship will be automatically sunk when the ship is hit in the captain's quarters. 

Tests that show when the captains quarters is properly implemented:

This will be for testing if hitting the captains quarters for the minesweeper sinks the ship.

|**Input:**   |**Output:**   |  **Did it meet the expected result(Y/N)** |   
|---|---|---|
| Click on enemies minesweeper’s captains quarters  |  Sink the ship |  Y |
| Click on enemies minesweeper non-captains quarters square.   |  Hit ship but not sink ship |  Y |
|  Click on enemies captains quarters after hitting the non-captains quarters square. | Sink the ship  |  Y |

This test will be for the Destroyer ship.

|**Input:**   |**Output:**   |  **Did it meet the expected result(Y/N)** |   
|---|---|---|
| Click on the destroyers captains quarters  |  Turns square orange. |  Y |
| Click on enemies minesweeper non-captains quarters square.| Hits ship but does not sink ship, which makes square yellow.  | Y  |
| Click on enemies captains quarters again.  | Sinks the ship and turns all squares yellow  | Y  |

This test will be for the Battleship.

|**Input:**   |**Output:**   |  **Did it meet the expected result(Y/N)** |
|---|---|---|
| Click on Battleships captains quarters  | Marks it orange to signify it has been hit once.  |  Y |
| Click on Battleships captains quarters again.  | Sinks ship turning all squares red. | Y  |
| Click on Battleships square that isn't the captains quarters.  | Turns square yellow and doesn't sink ship as long as some squares are still not hit.  |  Y |


***


**User Story #2**

As a user, I want to be able to use a sonar pulse so that I can have an easier way to find the enemies ships. 

Once a player has sunk a ship they will be able to use a sonar pulse twice. This sonar pulse will last one turn and will reveal any ships within a certain radius of where the pulse was selected. The pulse will spread out vertically and horizontally by 2 squares in each direction, and then will also reveal a 3x3 box with the middle being where the pulse originated. It will reveal a shape that resembles a plus with a box in the middle, which is 13 blocks total. 

Tests that show when the sonar functionality is properly implemented:

|**Input:**   |**Output:**   |  **Did it meet the expected result(Y/N)** |
|---|---|---|
| Clicks on sonar button before sinking an enemies ship.  | Pop-up alert saying you can’t use sonar yet.  | Y  |
|  Clicks on sonar button after sinking an enemy ship, and then clicks on the enemies board. | Reveals ships within the sonars radius until you make your next attack.  | Y  |
| Makes an attack after using the sonar last turn.  | Stops showing what the sonar revealed and makes attack.  | Y  |
| Clicks on sonar button after using the sonar once before, and then clicks on the enemies board to reveal their ships in the given area.  | Reveals ships within sonars radius until your next turn is taken.  | Y  |
| Clicks on sonar button after using the sonar twice before.  | Pop-up alert saying you can’t use sonar anymore. | Y  |
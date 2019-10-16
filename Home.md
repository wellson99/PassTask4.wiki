![](https://i2.wp.com/www.missjcreative.com.au/wp-content/uploads/2013/05/swinburne.png?resize=344%2C169)

# THIS IS OUR BATTLESHIP
## 1. Team and Title Details
![](https://user-images.githubusercontent.com/55526183/65663170-999dff80-e068-11e9-9a8e-2d75f113d7a7.jpg)

## 2. All files decription
1. DeploymentController : This file use to handle deployment input and draw deployment.
1. DiscoveryController : This file use to handle discovery input.
1. EndingGameController : To handle end game input.
1. GameController : Use to handle user input
1. GameLogic- Main function
1. GameResources : To load and show font ,images ,sound and music.
1. GameState : Use to load and save score.
1. MenuController : Use to handle main menu input.
1. UtilityFunctions : Use to draw the field, background and animation.
1. AIHardPlayer: This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship.
1. AIMediumPlayer：It will try and destroy a ship if it has found a ship
1. AIOption ： The different AI levels.
1. AIPlayer ：It can randomly deploy ships, it also has the functionality to generate coordinates and shoot.
1. AttackResult： Gives the result after a shot has been made.
1. BattleShipsGame： Main part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game.
1. Direction： Ship orientation.
1. ISeaGrid: Defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.
1. Player : Has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are detroyed. A Player can also attack.
1. ResultOfAttack： The result of an attack.
1. SeaGrid ：The SeaGrid is the grid upon which the ships are deployed.
1. SeaGridAdapter : Allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.
1. Ship: Shipname, size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed.
1. ShipName :The names of all of the ships in the game
1. Tile ：Knows its location on the grid, if it is a ship and if it has been shot before
1. TileView： The values that are visible for a given tile.

## 3. Project bug and issues
1. Missing System.Data
1. GameController static constructor error in GameController.cs
1. Foreach type and identifier error in GameResources.cs
1. Missing SwinGame SDK in UtilityFunctions.cs
1. Missing classes/object in 
* DeploymentController.cs
* DiscoveryController.cs
* UtilityFunctions.cs
* GameController.cs
* EndingGameController.cs
* GameLogic.cs
* GameResources.cs
* HighScoreController.cs
* MenuController.cs

## 4. Fixed bug and issues
* System.Data - **Peng**
* DeploymentController.cs - **Dickson**
* DiscoveryController.cs - **Peng**
* UtilityFunctions.cs - **Peng**
* GameController.cs - **Dickson**
* EndingGameController.cs - **Dickson**
* GameLogic.cs - **Peng**
* GameResources.cs - **Wilson**
* HighScoreController.cs - **Wilson**
* MenuController.cs - **Wilson**

## 5. Additional Features and Changes
* Change background image
* Change background music
* Add back button

## 6. List of functional issues discovered and documented
* Ship updown key cannot press using mouse
* Selecting a different difficulty level makes no difference to the gameplay.
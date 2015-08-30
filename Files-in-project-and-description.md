# Description of Battleship files

* DeploymentController.vb - Controls the players actions during the deployment phase
* DiscoveryController.vb - Handles the battle phase of the game
* EndingGameController.vb - Manages the interactions at the end of a game
* GameController.vb - Controls the game and is also responsible for player input and displaying current state
* GameLogic.vb - Controls the flow of the game by using a loop and loads and releases resources
* GameResources.vb - Creates objects that load the games graphics and music resources to be used by other files
* GameState.vb - Represents the state of the Battleships game play. Used to control the actions and view displayed to the player at any time
* HighScoreController.vb - Controls collecting and displaying high score data
* MenuController.vb - Handles the drawing and user interaction from the menus in the game. Include main menu, game menu and settings.
* UtilityFunctions.vb - Contains utility methods for drawing and interacting with the mouse.

***

* AIHardPlayer.vb - Controls the logic of the hard difficulty AI player who will play against the user.
* AIMediumPlayer.vb - Controls the logic of the medium difficulty AI player who will play against the user.
* AIOption.vb - Contains the different AI levels.
* AIPlayer.vb - Controls of the logic of the AI player when it involves randomly deploying ships and generates coordinates and shoots at tiles. Coordinate choice is based on difficulty of AI chosen.
* AttackResult.vb - Gives the result after a shot is made.
* BattleShipsGame.vb - Controls the game. It adds two players to the game and make sure that both players ships are all deployed before starting. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.
* Direction.vb - The direction the ship can be oriented.
* ISeaGrid.vb - Defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.
* Player.vb - Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are destroyed. A Player can also attach.
* ResultOfAttack.vb - Result of an attack.
* SeaGrid.vb - The SeaGrid is the grid upon which the ships are deployed.
* SeaGridAdapter.vb - The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented, it changes the view into a sea tile instead of a ship tile.
* Ship.vb - A Ship has all the details about itself. For example the ship name, size, number of hits taken and the location. It's able to add and remove tiles, track hits taken and tell if it's deployed and/or destroyed.
* ShipName.vb - The names of all of the ships in the game.
* Tile.vb - Tile knows its location on the grid, if it is a ship and if it has been shot before.
* TileView.vb - The values that are visible for a given tile.
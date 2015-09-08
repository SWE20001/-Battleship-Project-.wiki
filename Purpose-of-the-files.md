The purpose of all the files in the source code is as follows:
DeploymentController	The deployment controller controls the players’ actions during the deployment phase.


DiscoveryController	The battle phase in the game is done by this file

UtilityFunctions	This file includes a number of utility methods for drawing and interacting with the             Mouse.
 
MenuController	The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.

HighScoreController	This file controls the calculation and the display of the high score data

GameState	This file represents the state of the battleships game play. This is used to control the actions and view displayed to the player

GameResources	This file loads all the resources to be used in the game such as fonts, images, sounds, colors etc

GameLogic	This file carries out the functions such as opening the graphic window, loading resources and game looping

GameController	This file is responsible for controlling the game, managing the user input and displaying the current state of the game

EndingGameController	This file is responsible for managing the interactions at the end of a game


Apart from these src files, there are model source files, whose description is as follows:

AIHardPlayer	AIHardPlayer is a type of player.  This AI will know directions of ships 
When it has found 2 ship tiles and will try to destroy that ship. If that ship.
 
AIOption	This file contains the different AI difficulty level options.

AIPlayer	The AIPlayer is a type of player. It can read only deploy ships, it also has the functionality to generate coordinates and shoot at tiles.

AttackResult	AttackResult gives the result after a shot has been made.

AIMediumPlayer	The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship.

BattleShipsGame	The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players’ ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.

Direction	The direction the ship can be oriented

ISeaGrid	The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.

Player	         Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are destroyed. A Player can also attach.

ResultOfAttack	The result of an attack.

SeaGrid	The SeaGrid is the grid upon which the ships are deployed.

SeaGridAdapter	The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.

Ship	A Ship has all the details about itself. For example the shipname, size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed.

ShipName	The names of all of the ships in the game.

Tile	     Tile knows its location on the grid, if it is a ship and if it has been  shot before.

TileView	The values that are visible for a given tile.

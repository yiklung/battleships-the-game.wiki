# Team and Title Details
Team Members:
>- Bong Yik Lung
- Sim Min Khang
- Lau Hwee Seng
- Gary Yeo Kia Khay


|Table of Contents
|---
|[List of Battleships file and description ](#description)  
|[List for the some files (code or resources) that not being used or not needed ](#listofnotneed)  
|[Lists of functional issues](#functionissue)
| [Do and don'ts of both player and game system.](#do)

Title: battleships-the-game

<a name="description"/>
# List of Battleships file and description 
## bin folder
bin file folder is the folder that store compiled assemblies other code anywhere in the web application (such as code for pages) automatically references it.

## lib folder
lib folder store the any kind of custom code that doesn’t belong under controllers, models, or helpers.

## Resources folder
Resources folder contents the file that use to store the effect and the image of the game. This Resources folder contents the  folder as show as below.
* **animations folder** - animations folder is to store the animations of the game.
* **bundles folder** - bundles folder is a file directory with a defined structure and file extension, allowing related files to be grouped together as a conceptually single item.
* **fonts folder** - fonts folder is to store the fonts of the game.
* **images folder** - images folder is to store the image of the game.
* **panels folder** - panels folder is to store the panel of the game.
* **sound folder** - sound folder is to store the sound effects of the game.
* **highscores.txt** - highscores.txt store the high scores of the game
* **SwinGame.icns** - SwinGame.icns is a Macintosh OS X Icon file and it stores one or more images, typically which were originally.
* **SwinGame.ico** - SwinGame.ico is an image file format for computer icons in Microsoft Windows and it contain one or more small images at multiple sizes and colour depths.

## src folder
src folder store the code file of the controller and result of the action of the battleship. 

**Model folder**
*******

* AIHardPlayer.vb - AIHardPlayer.vb file contents the code of the hard level of the AI player.
* AIMediumPlayer.vb - AIMediumPlayer.vb file contents the code of the medium level of the AI player.
* AIOption.vb - AIOption.vb file contents the code of the option of the AI player.
* AIPlayer.vb - AIPlayer.vb file contents the code of the AI player.
* AttackResults.vb - AttackResults.vb file contents the code of the attack results.
* BattleShipsGame.vb - BattleShipsGame.vb file contents the code for access the BattleShips game
* Direction.vb - Direction.vb file contents the code of the direction.
* ISeaGrid.vb - ISeaGrid.vb file contents the code of the sea grid.
* Player.vb - Player.vb file contents the code of the Player action.
* ResultOfAttack.vb - ResultOfAttack.vb file contents the code of the result after attack.
* SeaGrid.vb - SeaGrid.vb file contents the code of the sea grid.
* SeaGridAdapter.vb - SeaGridAdapter.vb file contents the code of the adapter of the sea grid.
* Ship.vb - Ship.vb file contents the code of the ship.
* ShipName.vb - ShipName.vb file contents the code of the name of ship.
* Tile.vb - Tile.vb file contents the code of the tile.
* TileView.vb - TileView.vb file contents the code of view the tile.

*******

* DelopymentController.vb - DelopymentController.vb file contents the code of the delopyment of controll.
* DiscoveryController.vb - DiscoveryController.vb file contents the code of discovery control.
* EndingGameController.vb - EndingGameController.vb file contents the code of the ending game control.
* GameController.vb - GameController.vb file contents the code of the game control.
* GameLogic.vb - GameLogic.vb file contents the code of the game logic.
* GameResources.vb - GameResources.vb file contents the code of the game resources.
* GameState.vb - GameState.vb file contents the code of the game state.
* HighScoreController.vb - HighScoreController.vb file contents the code of the high score control.
* MenuController.vb - MenuController.vb file contents the code of the control of the menu.
* UtitiltyFunctions.vb - UtitiltyFunctions.vb file contents the code of utility functions.

## tmp folder
tmp folder is a folder that used to hold the temporary files.

## .gitignore
.gitignore file is the specifies intentionally untracked files that Git should ignore.

## build.sh
build.sh is the file that use for compile the program.

## clean.sh
clean.sh is the file that use for clean the program.

## contributors.txt
contributors.txt is the file that store the contributors name.

## out.log
out.log is a file that records either events that occur in an operating system or other software runs, or messages between different users of a communication software.

## README.md
README.md is the file that store the requirements and how to get started with this program.

## run.sh
run.sh is the file that use for run the program. 


<a name="listofnotneed"/>
# List for the files (code or resources) that not being used or not needed
There are not file that not being used or not needed. 

<a name="functionissue"/>
# Lists of functional issues.
>* Turn taken player to attack or being skipped.
>* Total points collected throughout the game process.
>* Placement of the battle ship on the map provided before the game.
>* Location or tile / cell that the player clicks or selects.
>* Interaction throughout the gaming process. e.g.: (bomb sound when attacking, in game BGM ...).
>* Total time used for every game-play.

<a name="do">
# Do and don'ts of both player and game system.
>##DO
>### Player
* Click on one button you think the enemy ship will be allocated at.
* Resume to click when you have sunk or hit an enemy's ship.
* Enter your name when you win or success beat any player on the top 10 score.

>### Game
* Proceed to other player when a player misses an attack.
* A status should be shown after the player clicked the space he selects.
* High score is being recorded to calculate top 10 players.
* proceed or let the player to continue on attacking when either the player successfully sunk a ship or hits a part of the enemy ship.
* Calculation of total points for one game.
* Calculate total timing for the game to end.
* Tell the players about the condition of the tile where they want to place their ship.
* Shown an error where if the step is not accessible by the player.

>##Don't
>###Player
* Click / select on the space where you have already selected.
* Click when on the enemy map.
* Click when you missed an attack.
* Exit the game when the game is half way through. This resets the game progress.

>###Game
* Proceed to starting the game without placing any battle ship on the map provided.
* Place the boat on the same tile as one of the ship is placed.
* Proceed to other place if the player hits a targeted cell during the game.
* Undo what the player did throughout the gaming process.


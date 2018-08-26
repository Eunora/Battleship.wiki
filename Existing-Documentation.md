# src
### /DeploymentController.vb
* controls the players actions during the deployment phase
* all code, including each method has been documented(input comment).

### /DiscoveryController.vb
* The battle phase is handled by the DiscoveryController.
* all code, including each method has been documented(input comment).

### /EndingGameController.vb
* responsible for managing the interactions at the end
* all code, including each method has been documented(input comment).

### /GameController.vb
* responsible for controlling the game, managing user input, and displaying the current state of the game.
* comment from a method or a property that has same sentences/meaning (need to shorten):
  1.   CurrentState---line24
  2.   HumanPlayer---line35
  3.   ComputerPlayer---line46  
* all code, including each method has been documented(input comment)
* **Except (need to consider to add comment)**
  1. PlayHitSequence method---line112
  2. PlayMissSequence method---line122

### /GameLogic.vb
* The basic code of the entire game from start to finish
* all code has been documented(input comment)

### /GameResources.vb
* responsible for the game media resources, such as images, fonts, sounds, and music.
* only 7 method has beeen documented(input comment)
* after coverted to c# , method that need to consider to add comment are:
  1. FreeResources---line264
  2. FreeMusic---line257
  3. FreeSounds---line250
  4. FreeImages---line243
  5. FreeFonts---line236
  6. NewMusic---line232
  7. NewSound---line228
  8. NewTransparentColourImage---line224
  9. NewTransparentColorImage---line220
  10. NewImage---line216
  11. NewFont---line212
  12. EndLoadingScreen---line198
  13. PlaySwinGameIntro---line158
  14. ShowLoadingScreen---line142
  15. LoadMusic---line49
  16. LoadSounds---line39
  17. LoadFonts---line6

### /GameState
* represent the state of the Battleships game play. This is used to control the actions and view displayed to the player.
* is a enum.
* all code has been documented(input comment).

### /HighScoreController.vb
* Controls displaying and collecting high score data.   (Data is saved to a file.)
* all code, including each method has been documented(input comment).

### /MenuController.vb
* handles the drawing and user interactions from the menus in the game. (include the main menu, game menu and settings menu.)
* all code, including each method has been documented(input comment).

### /UtilityFunctions.vb
* This includes a number of utility methods for drawing and interacting with the Mouse.
* comment from a method or a property that has same sentences/meaning (need to shorten):
  1. Message---line179
* only 7 method has beeen documented(input comment)
* after coverted to c# , method that need to consider to add comment are:
  1. DrawAnimationSequence---line263
  2. DrawAnimations---line257
  3. UpdateAnimations---line242
  4. AddAnimation---line224
  5. AddSplash---line218
  6. AddExplosion---line214


## Model
### /AIHardPlayer.vb
* This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. * If that ship is not destroyed it will shoot the other way. 
* Ship still not destroyed, then the AI knows it has hit multiple ships. 
* Then will try to destroy all around tiles that have been hit.
* comment from a method or a property that has same sentences/meaning (need to shorten):
  1. ShotAt---line23
  2. Source---line34
* all code, including each method has been documented(input comment).

### /AIMediumPlayer.vb
* The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship
* all code, including each method has been documented(input comment).

### /AIOption.vb
* is a enum
* The different AI levels.
* all code has been documented(input comment).

### /AIPlayer.vb 
* The AIPlayer is a type of player. It can readomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles
* comment from a method or a property that has same sentences/meaning (need to shorten):
  1. Row---line20
  2. Column---line34
* all code, including each method has been documented(input comment).

### /AttackResult.vb
* AttackResult gives the result after a shot has been made.
* comment from a method or a property that has same sentences/meaning (need to shorten):
  1. Value---line16
  2. Ship---line27
  3. Text---line39
* all code, including each method has been documented(input comment).

### /BattleShipsGame.vb
* It will add the two players to the game and make sure that both players ships are all deployed before starting the game.
* It also allows players to shoot and swap turns between player. 
* It will also check if players are destroyed.
* comment from a method or a property that has same sentences/meaning (need to shorten):
  1. Player---line34
* all code, including each method has been documented(input comment).

### /Direction.vb
* The direction the ship can be oriented.
* is a enum
* all code has been documented(input comment).

### /ISeaGrid.vb
* The ISeaGrid defines the read only interface of a Grid. 
* This allows each player to see and attack their opponents grid.
* comment from a method or a property that has same sentences/meaning (need to shorten):
  1. Item---line23
* all code, including each method has been documented(input comment).

### /Player.vb
* The PlayerGrid is just a normal SeaGrid where the players ships can be deployed and seen
* comment from a method or a property that has same sentences/meaning (need to shorten):
  1. Game---line22
  2. Ship---line98
  3. Shots---line111
  4. Missed---line128
* all code, including each method has been documented(input comment)
* **Except (need to consider to add comment)**
  1. Hits---line117
  2. score---line134

### /ResultOfAttack.vb
* The result of an attack.
* is a enum
* all code has been documented(input comment)

### /SeaGrid.vb
* The SeaGrid is the grid upon which the ships are deployed.
* The grid is viewable via the ISeaGrid interface as a read only grid. 
* This can be used in conjuncture with the SeaGridAdapter to  mask the position of the ships.
* all code, including each method has been documented(input comment)
* comment from a method or a property that has same sentences/meaning (need to shorten):
  1. Width---line29
  2. Height---line40

### /SeaGridAdapter.vb
* allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.
* all code, including each method has been documented(input comment)

### /Ship.vb
* A Ship has all the details about itself. 
* For example the shipname, size, number of hits taken and the location. 
* Its able to add tiles, remove, hits taken and if its deployed and destroyed.
* comment from a method or a property that has same sentences/meaning (need to shorten):
  1. Name---line23
  2. Size---line38
  3. Hits---line50
* all code, including each method has been documented(input comment)
* **Except (need to consider to add comment)**
  1. IsDestroyed---line119
  2. Direction---line73
  3. Column---line67

### /ShipName.vb
* The names of all of the ships in the game.
* all code has been documented(input comment)

### /Tile.vb
* Tile knows its location on the grid, if it is a ship and if it has been shot before
* all code, including each method has been documented(input comment)
* comment from a method or a property that has same sentences/meaning (need to shorten):
  1. Column---line41

### /TileView.vb
* The values that are visable for a given tile.
* is a enum
* all code, including each method has been documented(input comment)
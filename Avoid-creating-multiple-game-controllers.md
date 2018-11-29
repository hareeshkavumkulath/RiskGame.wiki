Instead of creating multiple game controllers, right now we have created a single game controller and passing it to the GameWindow, where it is assigned to a private variable controller and is used everywhere in the class.

Changed files are,
* SetPlayersWindow.java

    * GameController gameController = new GameController(game, gameInstructions);
      game.setCurrentPlayer(gameController.assignTerritories());
      GameWindow gameWindow = new GameWindow(game, gameController);

* GameWindow.java

    * public GameWindow(Game currentGame, GameController controller) {
	this.controller = controller;
      }


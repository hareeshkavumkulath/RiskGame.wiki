The game object created during the startup phase is passed to GameWindow and GameController so that we don't have to pass Game object as any parameter anywhere.

Changed files are,

* SetPlayersWindow.java
    Game game = new Game(map, playerList, cards, playerList.get(0));
    GameController gameController = new GameController(game, gameInstructions);
    GameWindow gameWindow = new GameWindow(game, gameController);

* GameController.java
    public Game game;
    public GameController(Game game, GameInstructions gameInstructions) {
	this.game = game;
	this.gameInstructions = gameInstructions;
    }

* GameWindow.java
    private Game game;
    public GameWindow(Game currentGame, GameController controller) {
		this.game = currentGame;
    }

There are so many function changes as part of this change. 
    

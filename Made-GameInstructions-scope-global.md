Since the instructions and updates are displaying in the observer window for every actions, it must be declared as a global object and pass it.

changed files are,

* SetPlayersWindow.java
    GameInstructions gameInstructions = new GameInstructions("Risk Game\r\n");
    GameController gameController = new GameController(game, gameInstructions);
    GameWindow gameWindow = new GameWindow(game, gameController);

* GameController.java
    public GameInstructions gameInstructions;
    public GameController(Game game, GameInstructions gameInstructions) {
	this.game = game;
	this.gameInstructions = gameInstructions;
    }

* GameWindow.java
    private GameInstructions gameInstructions;
    public GameWindow(Game currentGame, GameController controller) {
        this.gameInstructions = controller.getGameInstructions(); 
    }
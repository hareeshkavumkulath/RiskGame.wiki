Changed adjacent territories from the model class Territory to Territory

Changed files are,

1. com.risk.model.Territory

Changed from > ArrayList<String> adjacentTerritories;
        To > ArrayList<Territory> adjacentTerritories;

Changed getter and setter functions accordingly.

2. com.risk.controller.MapController

Created new method, public boolean addAdjacentTerritories(String mapInfo, ArrayList<Territory> territories) for adding the adjacent territories to each territories

Changed validateMap function to accommodate the new function after the processing of territories.

Changed all the places where it was calling adjacent territories.

3. com.risk.view.UploadWindow

Changed all the places where it was calling adjacent territories.

4. com.risk.view.GameWindow

Changed all the places where it was calling adjacent territories.

5. com.risk.view.AttackView

Changed all the places where it was calling adjacent territories.

6. com.risk.tests.MapControllerTests
 
Added new tests for the addAdjacentTerritories method.